# OverTheWire Natas — detailed write-ups

Natas is a web-security wargame in the browser. On each level I find the password
for the next level, then log in at `natasX.natas.labs.overthewire.org` with
username `natasX` and that password.

I keep passwords out of these notes (OverTheWire asks players not to publish them).
Payloads use `PASS` as a placeholder.

The `wechallinfo` line in the source and the "Submit Token" button belong to WeChall
(an external scoreboard). The `pass` value there is the current level's password, not
the next one, so I ignore it.

---

## Natas 0 — password in the page source

Text that is invisible on the page can still sit in the HTML.

**Solution:** `Ctrl + U` (View Source). The password was in an HTML comment.

**Why:** the browser sends comments, it just doesn't render them. They are not secret.

---

## Natas 1 — same, with right-click disabled

Blocking the right-click menu does not hide the source.

**Solution:** open the source with `Ctrl + U`. The password was again in a comment.

**Why:** right-click blocking is a cosmetic JS trick.

---

## Natas 2 — directory listing

A referenced file points to a folder you can browse.

**Clue:** the page says "There is nothing on this page", but the source has
`<img src="files/pixel.png">`.

**Solution:** the image is a 1x1 pixel, but it tells me a `files/` folder exists. I
opened `.../files/` directly. Directory listing was on, so it listed `users.txt`,
which held the password.

**Why:** with directory listing enabled, requesting a folder shows every file in it,
including ones nobody linked.

---

## Natas 3 — robots.txt

Hiding something from search engines does not hide it from people.

**Clue:** source comment "Not even Google will find it this time...".

**Solution:** "Google" sent me to `.../robots.txt`. It had a `Disallow:` line pointing
to a secret folder. I opened that folder and found `users.txt`.

**Why:** `robots.txt` is public and only asks bots not to index the listed paths. It
advertises the exact folders the developer wanted hidden.

---

## Natas 4 — Referer header check

The server trusts a header the client controls.

**Clue:** "Access disallowed. You are visiting from "..." while authorized users should
come only from http://natas5.natas.labs.overthewire.org/".

**Solution:**
```
curl -u natas4:PASS --referer "http://natas5.natas.labs.overthewire.org/" http://natas4.natas.labs.overthewire.org/
```
The response showed the password. One mistake slowed me down: splitting the command
with `\` broke it and sent an empty Referer. One line fixed it.

**Why:** the Referer says which page you came from, but the client sets it, so it can be
anything. Never gate access on it.

---

## Natas 5 — login cookie

Same as level 4, but the trusted value is a cookie.

**Clue:** "Access disallowed. You are not logged in." A cookie `loggedin=0` is set.

**Solution:**
```
curl -u natas5:PASS --cookie "loggedin=1" http://natas5.natas.labs.overthewire.org/
```

**Why:** the browser stores and sends cookies, so the user can edit them. Login state
belongs on the server in a signed session.

---

## Natas 6 — readable include file

A secret in a server-side file is still downloadable if it sits in the web root.

**Code:**
```php
include "includes/secret.inc";
if($secret == $_POST['secret']) { ... password ... }
```

**Solution:** I opened `.../includes/secret.inc` directly. The server served it as plain
text (it had no `<?php ?>` to run), which revealed `$secret`. I pasted that into the form.

**Why:** `include` reading a file does not protect it. Secret files belong outside the
web-accessible directory.

---

## Natas 7 — Local File Inclusion (LFI)

User input used as a file path lets you read files you shouldn't.

**Clue:** links `index.php?page=home` and `index.php?page=about`; a comment says the
password is in `/etc/natas_webpass/natas8`.

**Solution:**
```
http://natas7.natas.labs.overthewire.org/index.php?page=/etc/natas_webpass/natas8
```
The server included that file and printed its contents.

**Why:** the `page` parameter becomes a file path with no checks. Fix it by whitelisting
allowed pages.

---

## Natas 8 — reversing an encoding chain  ★

Encoding is reversible. If you see the algorithm, you can undo it.

**Code:**
```php
$encodedSecret = "3d3d516343746d4d6d6c315669563362";
function encodeSecret($secret) { return bin2hex(strrev(base64_encode($secret))); }
```
Read inside-out, the secret goes through: `base64_encode`, then `strrev`, then `bin2hex`.

**Solution — undo each step in reverse order:**
```
echo "3d3d516343746d4d6d6c315669563362" | xxd -r -p | rev | base64 -d
```
`xxd -r -p` undoes `bin2hex` (hex back to the reversed base64 string). `rev` undoes
`strrev`. `base64 -d` undoes the encode and gives the secret.

**Why:** base64, hex and reverse need no key and undo cleanly. They obfuscate, they
don't encrypt.

**Re-practice:** run each pipe stage alone and watch the value turn back into readable
text.

---

## Natas 9 — command injection  ★

My input lands straight inside a shell command, so I can run my own.

**Code:**
```php
$key = $_REQUEST["needle"];
if($key != "") { passthru("grep -i $key dictionary.txt"); }
```
`passthru()` runs a shell command and prints the output. `$key` goes in with no filtering.

**Solution (form input):**
```
anything; cat /etc/natas_webpass/natas10 #
```
This runs `grep -i anything; cat /etc/natas_webpass/natas10 # dictionary.txt`. `;` ends
grep and starts my command, `cat` prints the password file, `#` comments out the rest.

**Why:** the shell reads `;` as a separator, so my input becomes a new command. That is
command injection, which gives code execution as the web user. Fix it with
`escapeshellarg` or safe APIs.

**Re-practice:** `$_REQUEST` also reads GET, so the same attack works from the URL.

---

## Natas 10 — blacklist bypass / argument injection  ★

Blocking a few characters does not stop abuse of the command itself.

**Code:**
```php
if(preg_match('/[;|&]/',$key)) { print "Input contains an illegal character!"; }
else { passthru("grep -i $key dictionary.txt"); }
```
Now `;`, `|`, `&` are blocked, so the natas9 trick dies. Spaces, dots and slashes still pass.

**Solution (form input):**
```
. /etc/natas_webpass/natas11
```
This runs `grep -i . /etc/natas_webpass/natas11 dictionary.txt`. `.` is a regex that
matches any line, and grep takes several files, so I slipped the password file in as a
second file. grep printed `/etc/natas_webpass/natas11:<password>`. Use `.`, not `*`:
in grep `*` means "zero or more of the previous char", not "match anything".

**Why:** I used no banned character. Instead of a new command, I abused grep's own
feature. A character blacklist is weak. Whitelist or escape instead.

**Re-practice:** point grep at other readable files to feel "it reads whatever file I name".

---

## Natas 11 — XOR-encrypted cookie (known-plaintext attack)  ★

XOR with a short fixed key breaks once you know the plaintext.

**Code (key points):**
```php
$defaultdata = array("showpassword"=>"no", "bgcolor"=>"#ffffff");
// cookie out: base64_encode(xor_encrypt(json_encode($d)))
if($data["showpassword"] == "yes") { print "...password..."; }
```
The password shows only when `showpassword == "yes"`, but the default is `"no"` and I
don't know the key.

**The crypto fact:** `plaintext XOR ciphertext = key`.
- I know the plaintext: the default `{"showpassword":"no","bgcolor":"#ffffff"}`, exactly
  as PHP `json_encode` writes it.
- I have the ciphertext: my `data` cookie, base64-decoded.
- XOR them, recover the key (it came out as a short 4-byte repeating key).

**Solution (Python):**
```python
import base64
from urllib.parse import unquote

current = "PASTE_DATA_COOKIE"
current = unquote(current); current += "=" * (-len(current) % 4)
known  = '{"showpassword":"no","bgcolor":"#ffffff"}'
target = '{"showpassword":"yes","bgcolor":"#ffffff"}'
def xor(d,k): return bytes(d[i]^k[i%len(k)] for i in range(len(d)))
cipher = base64.b64decode(current)
ks = xor(known.encode(), cipher)
def find_key(s):
    for n in range(1,len(s)+1):
        if all(s[i]==s[i%n] for i in range(len(s))): return s[:n]
    return s
key = find_key(ks)
print(base64.b64encode(xor(target.encode(), key)).decode())
```
I set the `data` cookie to the output and reloaded. The password appeared.

**Why:** XOR with a short reused key falls to a known-plaintext attack: one known pair
leaks the key. The scheme also trusts a cookie I can rebuild. Keep state on the server;
if you must sign client data, use a real MAC with a server-only key.

**Re-practice:** change the known plaintext by one byte and watch the key come out wrong.
That's why it has to match PHP's `json_encode` exactly.

---

## Natas 12 — file upload to code execution  ★

The upload keeps the extension from a client-controlled field and only checks size.

**Code:**
```php
$target_path = makeRandomPathFromFilename("upload", $_POST["filename"]);
// ... checks filesize < 1000, nothing about the type
```
`makeRandomPathFromFilename` takes the extension from the `filename` POST field, which I
control. The save name is `upload/<random>.<ext>`.

**Solution:**
1. Make a file `shell.php`:
   ```php
   <?php echo file_get_contents("/etc/natas_webpass/natas13"); ?>
   ```
2. Upload it. In Burp, intercept the request and change the `filename` field from
   `<random>.jpg` to `<random>.php`. Forward.
3. Open the returned `upload/<random>.php`. The server runs it and prints the password.

**Why:** the server trusts the extension I send and stores uploads in a folder where PHP
executes. A `.jpg` name makes the server serve the file; a `.php` name makes it run the
file. That difference is the whole exploit. Fix it: whitelist and verify the real type,
rename with a server-set extension, and store uploads outside the web root.

**Re-practice:** upload the same bytes once as `.jpg` and once as `.php` and compare. As
`.jpg` the browser shows broken-image bytes; as `.php` the code runs.

---

## Natas 13 — image check bypass (polyglot)  ★

Same upload, now with an image check. The file has to look like an image.

**Code (new line):**
```php
else if (! exif_imagetype($_FILES['uploadedfile']['tmp_name'])) { echo "File is not an image"; }
```
`exif_imagetype()` reads only the first bytes of the file (the magic number) to decide
the type. It ignores the extension and the rest of the file.

**Solution:** build a polyglot that starts with an image signature and holds PHP after it.
```
GIF89a
<?php echo file_get_contents("/etc/natas_webpass/natas14"); ?>
```
`GIF89a` is the GIF magic number, so `exif_imagetype` passes it as a GIF. Then upload it
and, as in natas12, change the `filename` field to `.php` in Burp. Opening the saved
`.php` runs the code: the server treats `GIF89a` as junk and executes the `<?php ?>`.
First try I forgot the `.php` swap, so it saved as `.jpg` and the browser showed
"image cannot be displayed" (the upload worked, it just wasn't executed).

**Why:** `exif_imagetype` checks the start of the file, PHP runs everything after `<?php`.
The two checks look at different parts, so one file passes both. Fix it: re-encode the
image server-side, set the extension yourself, and store uploads where scripts can't run.

**Re-practice:** open the file in a hex view and see `GIF89a` sitting right before the PHP.

---

## Cross-level themes

The server keeps trusting what the client controls: the page source, hidden folders, the
`Referer` header, cookies, file paths, file extensions, image headers, and shell input.
None of these are a real check.

Two crypto lessons: encoding is not encryption (natas8), and weak crypto plus a known
plaintext is broken (natas11). One input lesson: blacklists leak (natas10); whitelisting
and escaping hold.

Tools so far: View Source (`Ctrl+U`), dev tools (`F12`), direct URLs, `curl` for headers
and cookies, shell (`xxd`, `rev`, `base64`, `grep`), Python for the XOR attack, and Burp
Suite for editing upload requests.

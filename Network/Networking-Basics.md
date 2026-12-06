# Network Models and Application Protocols

My notes on the OSI and TCP/IP models and the main application-layer
protocols: SMTP, POP3, Telnet, HTTP, HTTPS and DNS.

## The OSI model

OSI is a reference model, not real software. It splits network communication
into 7 independent layers so each one does a single job and uses the layer
below it. If one layer's technology changes (cable to Wi-Fi), the others don't
have to.

| # | Layer | Job | Examples |
| --- | --- | --- | --- |
| 7 | Application | Protocols programs speak | HTTP, DNS, SMTP, SSH |
| 6 | Presentation | Data format, encoding, encryption | TLS, Base64, UTF-8 |
| 5 | Session | Opening/keeping/closing a session | login session |
| 4 | Transport | Deliver to the right program, reliability | TCP, UDP, ports |
| 3 | Network | Deliver between networks | IP, routing, TTL |
| 2 | Data Link | Deliver inside one network | MAC, frames, ARP, switches |
| 1 | Physical | Bits as signals | cable, Wi-Fi, fiber |

Each layer wraps the data in its own header — this is **encapsulation**:
`data → segment (TCP) → packet (IP) → frame (MAC) → bits`. The receiver
unwraps it in reverse.

## The TCP/IP model

TCP/IP is the model the internet actually runs on. Same jobs, fewer layers (4):

| TCP/IP | OSI layers | Protocols |
| --- | --- | --- |
| Application | 5, 6, 7 | HTTP, DNS, SMTP, SSH, TLS |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP |
| Network Access | 1, 2 | Ethernet, Wi-Fi, ARP |

OSI explains, TCP/IP is used — but people number layers from OSI ("layer 7
attack", "L2 switch").

## TCP – Transmission Control Protocol

- **Job:** deliver data **reliably** between two programs (layer 4).
- **Connection-based:** before any data, the two sides open a connection with
  the **three-way handshake** — `SYN → SYN,ACK → ACK`. Closing uses `FIN`;
  `RST` tears a connection down hard (refused / error).
- **Reliable by design:**
  - every byte has a **sequence number**, so the receiver can reassemble data
    in order;
  - the receiver sends **ACKs**; anything not acknowledged is **re-sent**;
  - **flow control** and **congestion control** slow the sender down so it
    doesn't overwhelm the receiver or the network.
- **Cost:** all that checking adds overhead and delay.
- **Used by:** HTTP/HTTPS, SSH, SMTP, FTP — anything where losing data is not
  acceptable.
- **Security note:** the handshake is what a port scanner watches —
  `SYN → SYN,ACK` means the port is open, `SYN → RST` means closed.

## UDP – User Datagram Protocol

- **Job:** send data **fast**, with no guarantees (layer 4).
- **Connectionless:** no handshake — just fire a datagram and hope it arrives.
- **No** sequence numbers, **no** ACKs, **no** re-sending, **no** ordering. If
  a packet is lost, it's simply gone.
- **Why use it:** it's lightweight and low-latency. Good when speed beats
  perfection and a lost packet doesn't matter much.
- **Used by:** DNS (short query/answer), DHCP, VoIP, video streaming, games.

**TCP vs UDP:**

| | TCP | UDP |
| --- | --- | --- |
| Connection | handshake first | none, just send |
| Reliability | guaranteed, re-sends | best-effort |
| Order | kept | not kept |
| Speed | slower (overhead) | fast (light) |
| Use when | data must arrive | speed matters more |

## SMTP – Simple Mail Transfer Protocol

- **Job:** sending email (client → server, and server → server).
- **Ports:** 25 (server-to-server), 587 (client submission, with TLS), 465
  (older, TLS from the start).
- **TCP**, text-based. A conversation looks like `HELO`, `MAIL FROM`,
  `RCPT TO`, `DATA`.
- SMTP only **sends**. To read mail you use POP3 or IMAP.
- **Security:** plain SMTP sends everything in clear text, so it's often
  wrapped in TLS. Open/misconfigured SMTP servers can be abused to send spam
  or spoof the "From" address (phishing).

## POP3 – Post Office Protocol v3

- **Job:** downloading email from a server to one device.
- **Ports:** 110 (plain), 995 (over TLS).
- **TCP**, text-based. Commands like `USER`, `PASS`, `RETR`, `DELE`.
- By default POP3 **downloads and deletes** mail from the server, so it lives
  only on that one device. (IMAP, port 143/993, keeps mail on the server and
  syncs across devices — the modern choice.)
- **Security:** plain POP3 sends the username and password in clear text, so
  use the TLS version (995).

## Telnet

- **Job:** remote login / connecting to a service and typing commands.
- **Port:** 23. **TCP**, text-based.
- **Completely unencrypted** — everything, including the password, travels in
  clear text. Anyone sniffing the network can read it.
- Because of that it's **obsolete for remote login**; SSH (port 22) replaced
  it by doing the same thing with encryption.
- **Still useful as a tool:** `telnet host port` opens a raw TCP connection,
  so it can be used to poke other text-based services and read their banners
  (like a simpler netcat).
- **Security:** finding Telnet (port 23) open on a target is itself a finding —
  it means credentials can be captured.

## HTTP – HyperText Transfer Protocol

- **Job:** the protocol of the web — browser ↔ web server.
- **Port:** 80. **TCP**, text-based, request/response.
- The client sends a **request** (method + path + headers); the server sends
  a **response** (status code + headers + body).
- Common **methods:** `GET` (fetch), `POST` (send data), `HEAD` (headers only),
  `PUT`, `DELETE`.
- Common **status codes:** 200 OK, 301/302 redirect, 403 Forbidden,
  404 Not Found, 500 Server Error.
- **Headers** carry extra info: `Host`, `User-Agent`, `Cookie`, `Server`,
  `Content-Type`, caching headers.
- **Stateless:** each request is independent; cookies are used to remember a
  session between requests.
- **Security:** plain HTTP is clear text, so passwords, cookies and data can be
  read or changed in transit. It's also where most web attacks live
  (SQLi, XSS) — those work the same over HTTPS.

## HTTPS – HTTP Secure

- **Job:** the same HTTP, but inside an encrypted TLS connection.
- **Port:** 443.
- **HTTPS = HTTP + TLS.** First the browser and server do a **TLS handshake**
  (exchange certificate, agree on keys), then the normal HTTP requests travel
  encrypted.
- TLS gives three things:
  - **encryption** – nobody in between can read the traffic;
  - **integrity** – data can't be changed silently on the way;
  - **authentication** – the certificate proves the server is who it claims.
- **Security:** HTTPS protects data **in transit**, but it does **not** fix the
  website itself — SQL injection and XSS still work over HTTPS. A tool like
  Burp Suite can still see HTTPS traffic by sitting in the middle with its own
  certificate that you trust.

## DNS – Domain Name System

- **Job:** translate a name (`example.com`) into an IP address.
- **Port:** 53. Mostly **UDP** (quick question/answer), falls back to **TCP**
  for large replies.
- Works as a hierarchy: resolver → root servers → TLD servers (`.com`) →
  the domain's authoritative server.
- **Record types:**
  - `A` – name → IPv4
  - `AAAA` – name → IPv6
  - `CNAME` – alias (name → another name)
  - `MX` – mail server for the domain
  - `TXT` – free text (used for SPF, domain verification)
  - `NS` – which name servers are authoritative
- **Tools:** `dig name`, `nslookup name`.
- **Security:** DNS is where **subdomain enumeration** in recon starts
  (finding `admin.example.com`, `vpn.example.com`). Plain DNS is unencrypted,
  so it can be spoofed or monitored; DNS can also be abused to tunnel data out
  of a network.

## TLS / SSL – securing plaintext protocols

**SSL** was the old name, **TLS** is the modern version — people still say
"SSL" but it's TLS doing the work. It's not an application protocol; it's a
**security layer** that sits between the application and TCP. So the pattern is
always the same: take a plaintext protocol, run it **inside TLS**, and it's
now encrypted.

TLS gives three things:
- **encryption** – nobody in between can read the traffic;
- **integrity** – data can't be changed silently on the way;
- **authentication** – the server's **certificate** proves it's who it claims
  to be (signed by a Certificate Authority the client trusts).

**TLS handshake (simplified):** client says hello → server sends its
certificate → they agree on keys → from then on everything is encrypted.

**How existing plaintext protocols get secured** — same idea for each, just
a different port:

| Plaintext | Secured with TLS | Port |
| --- | --- | --- |
| HTTP (80) | HTTPS | 443 |
| SMTP (25) | SMTP + TLS | 587 / 465 |
| POP3 (110) | POP3S | 995 |
| IMAP (143) | IMAPS | 993 |

**Security note:** TLS protects data **in transit** only. It does **not** fix
the application behind it — SQLi and XSS still work over HTTPS. And because
TLS trusts certificates, a tool like **Burp Suite** can read HTTPS traffic by
putting its own certificate in the middle (one you choose to trust for
testing).

## SSH replacing Telnet

Telnet and SSH do the same job — remote login and running commands on another
machine — but:

- **Telnet (23)** sends everything, **including the password**, in clear text.
  Anyone sniffing the network reads it.
- **SSH (22)** does the same thing **encrypted**, plus it **authenticates the
  server** (so you're not talking to an impostor) and supports **key-based
  login** instead of passwords.

That's why SSH **replaced** Telnet for remote access. The lesson is the same
as TLS: the old protocol wasn't redesigned — a secure one took its place.
SSH also carries other things over its encrypted channel: `scp`/`sftp` for
files, and port forwarding (tunnels).

## VPN – Virtual Private Network

- **Job:** build a **secure, encrypted tunnel** across an insecure network
  (like the public internet), so two sides act as if they're on the **same
  private LAN**.
- **How:** your traffic is encrypted and wrapped ("encapsulated"), sent through
  the tunnel to the VPN server, then unwrapped and forwarded on. This is why a
  VPN can both **protect** traffic on untrusted Wi-Fi and let you **reach
  internal resources** remotely.
- **Difference from TLS:** TLS secures **one connection** (one app, one site).
  A VPN secures **the whole connection / everything you send**, at a lower
  level, regardless of which app.
- **Protocols:** WireGuard, OpenVPN, IPsec.
- **Security note:** in pentesting, a VPN is often how you get **onto the
  internal network** in the first place; from a defender's side, a VPN exposes
  an authentication surface worth attacking.

## Wireshark – reading network traffic

Wireshark is the tool for **capturing and analyzing** network traffic packet by
packet. It's how I actually *see* the protocols above on the wire — the TCP
handshake, an HTTP request, a DNS query. It reads live traffic or a saved
capture file (`.pcap` / `.pcapng`).

### The three panes

- **Packet list** (top) — one line per packet: number, time, source, destination,
  protocol, info. The `No.` column is a running number.
- **Packet details** (middle) — the selected packet broken down by layer
  (Frame → Ethernet → IP → TCP → HTTP…). You expand each layer to read its fields.
- **Packet bytes** (bottom) — the raw hex, with readable ASCII on the right.

### Capture filters vs display filters (key difference)

- **Capture filter** — applied *while recording*. Packets that don't match are
  **never saved**. Decided before capture.
- **Display filter** — applied to an *already-saved* file. Non-matching packets
  are just **hidden** (not deleted). This is the one used most in analysis.

Golden rule: *"if you can click on it, you can filter it"* — most filtering is
done from the **right-click menu**, no typing needed.

### Right-click filtering options

- **Apply as Filter** — instantly show only packets with the clicked value.
- **Conversation Filter** — show the whole conversation between two hosts
  (by IP + port).
- **Colourise Conversation** — highlight a conversation by colour *without*
  hiding the rest.
- **Prepare as Filter** — build a filter query but don't run it yet (combine with
  `and` / `or`).
- **Apply as Column** — add a field as its own column across all packets.

### Simple display filter queries (typed)

| Goal | Filter |
| --- | --- |
| By protocol name | `http`, `dns`, `arp`, `ftp` |
| By TCP port | `tcp.port == 80` |
| By UDP port | `udp.port == 53` |
| By IP (src or dst) | `ip.addr == 192.168.1.2` |

The **status bar** (bottom) always shows total vs displayed packet counts.

### Follow Stream

Wireshark shows data packet-by-packet, but **Follow Stream** reassembles a whole
connection into one readable flow, as it looked at the application level
(`right-click → Follow → TCP/HTTP Stream`). You can read HTML, and also
**unencrypted usernames, passwords and transferred data**. Blue = server, red =
client. Following a stream auto-applies a filter — clear it with the **X** in the
filter bar.

### Useful analysis features

- **Go to packet:** `Ctrl + G` → type the packet number (fast jump when you know it).
- **Find packet:** `Ctrl + F` → search by **String** in **Packet details**
  (find text like a name, a flag, an IP).
- **Expert Information** (`Analyze → Expert Information`) — Wireshark flags anomalies
  by severity: **Errors** (red), **Warnings** (yellow), **Notes** (cyan),
  **Chats** (grey). Quick way to see "where something went wrong" in a capture.
- **Export Objects** (`File → Export Objects → HTTP…`) — pull out whole files that
  were transferred (images, `.txt`, etc.).
- **Export Packet Bytes** (`Ctrl + H`) — save the raw bytes of a selected field
  (e.g. a JPEG section) to a file — an alternative way to extract data.
- **Packet comments** — notes attached to a packet, shown in the Frame section.

### Security note

Wireshark makes the risk of **plaintext protocols** concrete: on HTTP, Telnet,
FTP, plain SMTP/POP3, you can literally read credentials and content in Follow
Stream. Over HTTPS/TLS the same traffic is encrypted and unreadable — which is
exactly why the plaintext protocols got secured. It's a core tool for traffic
analysis, forensics and incident investigation.

## Nmap – network scanning

Nmap is the standard tool for **discovering hosts and scanning ports** — the
reconnaissance step before any attack. It answers: what machines are alive, what
ports are open, and what services (and versions) are running behind them. This is
the "grown-up" version of the Python port scanner I built.

### Host discovery

- **`-sL`** — list scan: just list the targets, don't scan them.
- **`-sn`** — ping scan: find which hosts are **alive**, no port scan.
- **`-Pn`** — treat all hosts as online (skip the alive-check). Useful when a host
  blocks pings but is actually up.

### Port scan types

- **`-sT`** — TCP **connect** scan: completes the full three-way handshake
  (`SYN → SYN,ACK → ACK`). No root needed, but noisy — the target logs a full
  connection. (This is exactly what my port scanner does.)
- **`-sS`** — TCP **SYN** scan ("half-open"): sends only the `SYN`, sees the
  reply, never finishes the handshake. Faster and stealthier; needs root.
- **`-sU`** — UDP scan (for DNS, DHCP, SNMP, etc.).

Open vs closed, as seen on the wire: `SYN → SYN,ACK` = open, `SYN → RST` = closed.

### Specifying ports

- **`-p <range>`** — scan specific ports: `-p80`, `-p1-1000`, `-p22,80,443`.
- **`-p-`** — scan **all** 65535 ports.
- **`-F`** — fast mode: only the 100 most common ports.

### Service & OS detection

- **`-sV`** — service **version** detection (what's really running, e.g.
  `OpenSSH 8.2`). This is the banner-grabbing idea from my scanner, done properly.
- **`-O`** — OS detection (guess the operating system).
- **`-A`** — aggressive: OS + version detection + traceroute + scripts, all at once.

### Timing (`-T0` to `-T5`)

Controls how fast/aggressive the scan is: **paranoid (0), sneaky (1), polite (2),
normal (3), aggressive (4), insane (5)**. Lower = slower and quieter (harder to
detect); higher = faster and louder. `-T4` is the common default for labs.
Fine-grained control: `--min-rate` / `--max-rate` (packets/sec),
`--min-parallelism` / `--max-parallelism` (parallel probes), `--host-timeout`.

### Output / reports

- **`-oN <file>`** — normal (human-readable) output.
- **`-oX <file>`** — XML output (for tools).
- **`-oG <file>`** — grep-able output.
- **`-oA <basename>`** — save in all major formats at once.

### Real-time output

- **`-v`** — verbose (`-vv`, `-v4` for more).
- **`-d`** — debug (`-d9` for max).

### Typical usage

```
nmap -sS -sV -p- -T4 10.10.10.5        # stealthy SYN scan, all ports, versions
nmap -sn 10.10.10.0/24                 # who's alive on this subnet
nmap -A -oA scan_result 10.10.10.5     # full scan, save all output formats
```

**Security note:** scanning is reconnaissance — only scan systems you own or have
permission to test (`scanme.nmap.org` is Nmap's legal practice target). On a real
engagement, scan type and `-T` timing are chosen to balance speed against being
noticed by the defender's monitoring (exactly the kind of traffic Wireshark/an IDS
would flag).

## tcpdump – capturing traffic from the command line

tcpdump does the same job as Wireshark but in the terminal, with no GUI. It's the
tool to reach for on a server. Capturing live traffic needs **root** (`sudo`);
reading a saved `.pcap` does not.

### Core flags

- **`-i <interface>`** — which network card to listen on (`-i eth0`, `-i any`).
- **`-w file.pcap`** — write captured packets to a file.
- **`-r file.pcap`** — read packets from a file.
- **`-n`** — don't resolve IPs to names (faster, shows raw addresses).
- **`-c <n>`** — stop after n packets.
- **`-e`** — also show MAC (Ethernet) addresses (needed for ARP).

### Filters (same whether capturing or reading a file)

- **By host:** `host 1.2.3.4`, or `src host` / `dst host` for one direction.
- **By port:** `port 53`, or `src port` / `dst port`.
- **By protocol:** `tcp`, `udp`, `icmp`, `arp`, `ip`, `ip6`.

Combine filters with **`and`**, **`or`**, **`not`**:
```
tcpdump -r traffic.pcap host 1.1.1.1 and tcp -n
```

### Reading ARP (who-has / is-at)

```
tcpdump -r traffic.pcap -n -e arp
```
`who-has 192.168.1.5 tell 192.168.1.9` means .9 is asking for .5's MAC. The reply
`192.168.1.5 is-at <MAC>` answers it. The source MAC of the request belongs to the
host doing the asking (.9).

### TCP flags (header bytes)

`tcp[13]` is the byte that holds the TCP flags (SYN, ACK, FIN, RST, PSH, URG). You can
filter on a flag by testing that byte, which is how you spot scans (lots of lone SYNs).

### Counting

Pipe the output to `wc -l` to count matching packets:
```
tcpdump -r traffic.pcap src host 192.168.124.1 -n | wc -l
```

**Security note:** on plaintext protocols tcpdump exposes credentials just like
Wireshark. A burst of lone-SYN packets from one host is a port scan in progress.

## ss / netstat – open ports and live connections

These show the local side of the network: what's listening and what's connected.
`ss` is the modern tool, `netstat` the older one.

- **Open/listening ports and the owning process:**
  ```
  ss -tulnp
  ```
  `t` = TCP, `u` = UDP, `l` = listening only, `n` = numeric, `p` = show the process
  (needs sudo). `netstat -tulnp` does the same.
- **Active connections:** `ss -tn` (established TCP sessions).
- **Who holds a port:** `sudo lsof -i :80`.
- **Running services (systemd):** `systemctl list-units --type=service --state=running`.

**Security note:** fewer listening ports means a smaller attack surface. On a host,
`ss -tnp` can expose a suspicious outbound connection, such as a backdoor calling a
C2 server. Nmap scans ports from **outside** (what an attacker sees); `ss` shows them
from **inside** (what the system actually runs).

## Quick port reference

| Port | Protocol | Transport | Encrypted? |
| --- | --- | --- | --- |
| 20, 21 | FTP | TCP | No |
| 22 | SSH | TCP | Yes |
| 23 | Telnet | TCP | No |
| 25 | SMTP | TCP | No (plain) |
| 53 | DNS | UDP/TCP | No (plain) |
| 80 | HTTP | TCP | No |
| 110 | POP3 | TCP | No (plain) |
| 143 | IMAP | TCP | No (plain) |
| 443 | HTTPS | TCP | Yes |
| 465/587 | SMTP (TLS) | TCP | Yes |
| 993 | IMAP (TLS) | TCP | Yes |
| 995 | POP3 (TLS) | TCP | Yes |

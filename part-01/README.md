# Cybersecurity Journey: Week 1 (Networking and Linux Foundations)

## What I did

| Day | Topic | Hands-on |
|---|---|---|
| 1 | OSI model, packet capture | Captured ARP, ICMP and DNS traffic with tcpdump and Wireshark |
| 2 | IPv4, CIDR, subnetting, VLSM | Worked subnets by hand, verified with `ipcalc`, designed a 4-subnet VLSM plan |
| 3 | DNS, DHCP, ARP | `dig` for record types and resolution, studied the DORA exchange and ARP cache |
| 4 | Linux fundamentals | File system, permissions, text tools, OverTheWire Bandit levels 0-32 |
| 5 | TCP, UDP, scanning | Captured a full handshake and teardown, compared open vs closed port replies |
| 6 | HTTP, TLS, certificates | `curl -v`, `openssl s_client`, broken-certificate test sites |

## Findings worth remembering

- **WSL2 sends DNS over the loopback interface.** My `dig` and `nslookup` queries never appeared on `eth0`. A capture on `any` showed them on `lo`, going to WSL's built-in DNS forwarder, which relays them through Windows.
- **A quiet network is never silent.** An unfiltered capture was full of mDNS, SSDP and IPv6 housekeeping from the host. Knowing this baseline is what makes anomalies stand out in threat hunting.
- **MAC addresses change at every hop; IP addresses don't.** ARP only works on the local subnet because requests are broadcasts that routers don't forward.
- **Port states look different on the wire.** An open port answers a SYN with SYN-ACK, a closed port answers with a reset, and a filtered port stays silent. The SYN probe also looked unlike a normal connection (small window, almost no TCP options), which is a trait detection rules can use.
- **TLS gives three properties:** confidentiality, integrity and authentication. Skipping verification (`curl -k`) keeps the encryption but loses the authentication.
- **The hostname travels in the TLS Client Hello (SNI), not in DNS.**
- **Modern TLS is already moving to post-quantum.** My connection to a major site negotiated a hybrid X25519 + ML-KEM key exchange.

## OverTheWire Bandit: what I learned (levels 0-32)

Bandit is a wargame that teaches the Linux shell by making you find the password for the next level. I'm keeping the solutions and passwords out of this repo, as the game asks, and writing down the skills instead.

| Skill area | What I practised and learned |
|---|---|
| Files and shell quirks | Reading files with unusual names (a bare `-` is read as standard input, so `./-` forces a file path), hidden files, and names with spaces |
| Searching | Using `find` with size, owner and permission filters, and `grep` with patterns to locate data in large files and directories |
| Text processing | Chaining `sort`, `uniq`, `cut`, `tr` and `base64` in pipelines, and why `uniq` needs sorted input |
| Remote access | SSH with passwords and private keys, key file permissions, and port options |
| Networking tools | `nc` to talk to a port, `openssl s_client` for TLS services, and `nmap` with `-sV` to find which port in a range runs which service |
| Privilege escalation basics | setuid binaries run with the **file owner's** privileges, which makes flawed ones a path to escalation |
| Scheduled tasks | Reading cron entries (`* * * * *` means every minute). A cron job is risky when it runs as a more privileged user and executes something a lower-privileged user can modify |
| Scripting | Writing a bash `for` loop to try all 10,000 four-digit PINs against a local service, my first taste of scripted brute force and why rate limiting and lockouts matter |
| Version control | Using `git` to inspect history, branches and tags, where data that was "removed" can still be recovered |

**Biggest takeaway:** attackers rarely need exotic exploits. Misconfigured permissions, readable files, weak credentials and over-privileged scheduled jobs go a long way, and those same patterns are what defenders audit for.

## Where I was wrong

A self-check quiz showed gaps in subnet math for prefixes that don't fall on an octet boundary, cookie flags (`HttpOnly` vs `Secure` vs `SameSite`), wildcard certificate scope, and the difference between closed and filtered ports. I'm fixing these with flashcards and targeted practice.

*Notes are my own work from lab sessions. No challenge solutions or credentials are published here.*

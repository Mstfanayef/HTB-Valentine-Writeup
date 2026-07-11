# Valentine — HackTheBox Write-Up

**Heartbleed (CVE-2014-0160)**

---

## Machine Information

| Field | Details |
|---|---|
| **Platform** | HackTheBox |
| **OS** | Linux (Ubuntu) |
| **Difficulty** | Easy |
| **CVE** | CVE-2014-0160 |
| **Access** | root |

## 1. Enumeration

An Nmap scan revealed SSH and HTTP/HTTPS open on an Ubuntu host. A vulnerability scan against the relevant ports was run to check for known CVEs.

```bash
nmap -Pn $t --script "vuln" --min-rate 500 -p22,80,443 -n -v
```

Web fuzzing uncovered /decoder, /encoder, and /dev paths. The /dev directory contained hype_key and notes.txt.

notes.txt hinted at unfinished encoder/decoder functionality on the site. hype_key contained hex-encoded data that decoded to an RSA private key, saved for later use.

## 2. The Vulnerability

The vulnerability scan flagged port 443 as vulnerable to Heartbleed (CVE-2014-0160), a critical information-disclosure flaw in OpenSSL's TLS heartbeat extension, allowing an attacker to read up to 64KB of server process memory per request without authentication.

## 3. Exploitation

Ran a public Heartbleed exploit script against the target.

```bash
searchsploit -m 32764
python2 32764.py <target-ip> -p 443
```

The resulting memory dump contained a Base64-encoded string that decoded to the plaintext heartbleedbelievethehype.

Using the recovered RSA private key as the SSH identity and the leaked string as its passphrase, SSH authenticated successfully as the user hype.

```bash
ssh -i hype_key hype@<target-ip>
```

## 4. Privilege Escalation

While enumerating hidden files as hype, a hidden .devs directory contained a root-owned Unix domain socket, readable/writable by the hype group.

```bash
srw-rw----  1 root hype  0 Feb  8 12:00 dev_sess
```

Interacting with the socket initially failed due to an unsupported TERM type; setting it resolved the issue, and attaching via tmux dropped directly into a root shell.

```bash
export TERM=xterm
tmux -S ./.devs/dev_sess
```

## 5. Lessons Learned

- Outdated OpenSSL versions vulnerable to Heartbleed can leak sensitive in-memory data such as credentials and secrets without authentication.
- Developer notes and "to-do" comments left on production web servers can leak internal hints about hidden functionality or credentials.
- Private keys should never be stored in a web-accessible directory, encoded or not.
- Root-owned Unix sockets left accessible to lower-privileged users/groups can be abused as a direct privilege escalation path.
- Always check for and set required environment variables (like TERM) when interacting with unusual services such as raw sockets or tmux sessions.

---

*Write-up by [Mostafa Nayef](https://github.com/Mstfanayef)*

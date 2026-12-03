<div align="center">

# 🟩 Hack The Box Writeups

**My walkthroughs and notes for Hack The Box machines: enumeration, foothold, privilege escalation, and what I learned along the way.**

[![HTB](https://img.shields.io/badge/Hack%20The%20Box-111927?style=for-the-badge&logo=hackthebox&logoColor=9FEF00)](https://app.hackthebox.com/)
[![YouTube](https://img.shields.io/badge/YouTube-@v1epaix-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@v1epaix)
[![Website](https://img.shields.io/badge/Website-viepaix.dev-000000?style=for-the-badge&logo=googlechrome&logoColor=white)](https://viepaix.dev)

</div>

---

## ⚠️ Disclaimer

These writeups are for **educational purposes only**. Every technique here was used against intentionally vulnerable machines in the legal Hack The Box lab environment.

- I only publish writeups for **retired machines**, following the [Hack The Box Terms of Service](https://www.hackthebox.com/tos). Active machines stay private until they retire.
- **Don't use any of this against systems you don't own or don't have explicit written permission to test.** Unauthorized access is illegal.
- Flags and password hashes are redacted. Do the box yourself and get them.

---

## 📂 Repository Structure

```
.
├── README.md
├── linux/
│   ├── easy/
│   │   └── <machine-name>/
│   │       ├── README.md        # the writeup
│   │       ├── images/          # screenshots
│   │       └── scripts/         # exploits / helper scripts
│   ├── medium/
│   ├── hard/
│   └── insane/
└── windows/
    ├── easy/
    ├── medium/
    ├── hard/
    └── insane/
```

---

## 📋 Machine Index

| Machine | OS | Difficulty | Key Techniques | Writeup |
|---|---|---|---|---|
| _Example_ | 🐧 Linux | 🟢 Easy | Web enum, SQLi, SUID abuse | [Link](linux/easy/example/README.md) |
| _Example_ | 🪟 Windows | 🟡 Medium | SMB enum, Kerberoasting, SeImpersonate | [Link](windows/medium/example/README.md) |

<details>
<summary><b>Difficulty legend</b></summary>

| Icon | Difficulty |
|---|---|
| 🟢 | Easy |
| 🟡 | Medium |
| 🔴 | Hard |
| 🟣 | Insane |

</details>

---

## 🧭 Methodology

Every writeup follows roughly the same flow:

1. **Reconnaissance**: port scanning, service and version detection
2. **Enumeration**: digging into each service (web, SMB, LDAP, FTP, etc.)
3. **Initial Foothold**: finding and exploiting the entry point
4. **Lateral Movement**: pivoting between users, if needed
5. **Privilege Escalation**: getting to root / SYSTEM
6. **Lessons Learned**: takeaways, mistakes, and how to defend against it

---

## 🛠️ Tools I Use

| Category | Tools |
|---|---|
| **Recon** | `nmap`, `rustscan`, `masscan` |
| **Web** | Burp Suite, `ffuf`, `gobuster`, `feroxbuster`, `nikto`, `whatweb` |
| **Exploitation** | Metasploit, `searchsploit`, `sqlmap`, custom scripts |
| **Windows / AD** | Impacket, NetExec, BloodHound, Evil-WinRM, Rubeus, Mimikatz |
| **Privesc** | linPEAS, winPEAS, `pspy`, GTFOBins, LOLBAS |
| **Cracking** | `hashcat`, John the Ripper |
| **Shells / Pivoting** | `nc`, `socat`, Chisel, Ligolo-ng |

---

## 📚 Resources

- [Hack The Box](https://www.hackthebox.com/)
- [HackTricks](https://book.hacktricks.wiki/)
- [GTFOBins](https://gtfobins.github.io/)
- [LOLBAS](https://lolbas-project.github.io/)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)
- [IppSec's videos](https://www.youtube.com/@ippsec)
- [0xdf's writeups](https://0xdf.gitlab.io/)

---

## 📬 Contact

- **YouTube:** [@v1epaix](https://youtube.com/@v1epaix)
- **Website:** [viepaix.dev](https://viepaix.dev)
- **GitHub:** [@viepaix](https://github.com/viepaix)

If you spot a mistake or know a cleaner path through a box, open an issue or a PR.

<div align="center">

**Happy hacking 🏴‍☠️**

</div>

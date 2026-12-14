---
title: "Assessment Field Notes: DoubleTake (Hack The Box)"
published: true
description: "Independent penetration testing notes for DoubleTake (HTB) by AraizCorp, validating CVE-2026-123158 with SALTPHANTOM-SSH and escaping Docker via /deploy."
tags: cybersecurity, hackthebox, pentesting, infosec
series: "HackTheBox Enterprise Assessments"
cover_image: "https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-01.png"
---

# Assessment Field Notes: DoubleTake (Hack The Box)

![Hack The Box](https://img.shields.io/badge/Platform-Hack%20The%20Box-green.png?style=for-the-badge&logo=hackthebox) ![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen.png?style=for-the-badge) ![OS](https://img.shields.io/badge/OS-Linux-blue?style=for-the-badge)

Independent field notes from **AraizCorp Security Labs** covering **DoubleTake** (Hack The Box).

> **Associated Tooling:** [araizcorp/CVE-2026-123158-SALTPHANTOM-SSH](https://github.com/araizcorp/CVE-2026-123158-SALTPHANTOM-SSH) · [GitHub Writeup](https://github.com/araizcorp/araizcorp-writeups/tree/main/hackthebox/doubletake)

---

## 1. Recon & Initial Access (`SALTPHANTOM-SSH`)

```bash
nmap -p- --min-rate=2000 -T4 10.129.248.123
nmap -sV -sC -p 22,80 10.129.248.123
```

Port `80/tcp` requires Basic Auth (`Zentara`), while `22/tcp` runs OpenSSH 10.6 on Alpine/musl. Validating `alpine` with `saltphantom_ssh.py` (`CVE-2026-123158`) yielded an interactive container shell:

```bash
python saltphantom_ssh.py 10.129.248.123 -p 22 -u alpine -i
```

![Service discovery](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-01.png)
![SALTPHANTOM-SSH foothold](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-02.png)

---

## 2. Lateral Pivot (`bob`)

Enumerating the container's home directory uncovered `zentara.default/logins.json` with Base64-encoded credentials (`bob:CorrectHorseBatteryStaple`), granting SSH access as `bob`.

![Firefox profile](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-03.png)
![Profile directory](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-04.png)
![Recovered logins.json](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-05.png)
![SSH access as bob](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-06.png)
![User flag](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-07.png)

---

## 3. Host Escape (`/deploy` → `root`)

The `Zentara` `/deploy` endpoint extracts uploaded `.tar` / `.tar.xz` archives via Docker. Staging a static `xz` binary into `/usr/bin/xz` (`workspace=/`) and triggering `.tar.xz` extraction (`workspace=/workspace`) executed our payload as host `root` (`CVE-2026-41567`).

![Static xz compilation](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-08.png)
![Packaging plant.tar](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-09.png)
![Uploading plant.tar](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-10.png)
![Triggering decompression](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-11.png)
![Host root callback](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-12.png)
![Root flag](https://raw.githubusercontent.com/araizcorp/araizcorp-writeups/main/hackthebox/doubletake/images/step-13.png)

---

## 4. Key Takeaways

- Enforce `PasswordAuthentication no` on SSH and patch `musl` / OpenSSH (`CVE-2026-123158`).
- Upgrade Docker Engine beyond `29.5.0` (`CVE-2026-41567`).
- Never ship browser profiles or cached credentials inside container images.

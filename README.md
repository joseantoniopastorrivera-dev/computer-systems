<p align="center">
  <img src="docs/assets/header.svg" alt="Computer Systems: SI, 1st year of DAM, hardware, Linux and networks" width="100%">
</p>

<p align="center"><b>Operating systems, hardware, networks and system administration: theory, practicals, Bash scripting and cloud servers.</b></p>

Coursework for the Computer Systems module (SI), 1st year of DAM (Multiplatform Application Development), taught by Miguel Ángel Benito at IES Isidra de Guzmán. The repository follows the three terms of the course.

---

## Getting started

```bash
git clone https://github.com/joseantoniopastorrivera-dev/computer-systems.git
cd computer-systems
bash 2a-evaluacion/script-menu-examen.sh
```

The exam script opens a numbered menu and prints the Bash command that answers each option. Open the `.odt` files with LibreOffice and the `.pkt` file with Cisco Packet Tracer. GitHub Actions runs markdownlint on every Markdown file; run it locally with `npx markdownlint-cli2 "**/*.md"`.

---

## Terms

| Folder | Practical work | Topics |
| --- | --- | --- |
| `1a-evaluacion/` | Activities 1 to 5 and 7 to 11 (getting started, distributions, cabling, networks, first server, subnetting), a binary-to-decimal exercise, a first network in Cisco Packet Tracer, a list of likely exam questions and the theory summary | Hardware, computer architecture, components, networks, cabling (UTP, FTP, STP, fibre), Wi-Fi (2.4 GHz and 5 GHz), IP addressing and subnetting |
| `2a-evaluacion/` | Notes on Bash commands and on servers and DNS, a servers and services cheat sheet (HTML), `grep` and pipe practicals, pipe exercises with solutions, a menu exercise, an exam exercise guide and the exam menu script | Linux administration, the Bash shell, pipes, advanced filters (`grep`, `awk`, `sort`, `wc`, `uniq`), octal permissions, processes (`ps aux`) and scripting (`.sh` and interactive menus) |
| `3a-evaluacion/` | Theory for the third-term exam | Remote server guides and configuration, secure access (SSH), cloud deployment (AWS, Elastic IP, security groups), web servers (NGINX with wildcards and subdomains) and DNS |

---

## Technical summary

<details>
<summary><b>Term 1: hardware and architecture</b></summary>

| Topic | Key idea |
| --- | --- |
| Von Neumann model | Memory holds data and instructions in one shared space; the CPU (control unit and ALU) processes them in sequence over a bus system |
| RAM | Volatile and fast: temporary working space |
| ROM | Non-volatile: holds the boot firmware (BIOS or UEFI) |
| Cache | Extremely fast and close to the CPU: speeds up frequent accesses |
| Secondary storage (HDD, SSD) | Non-volatile: permanent storage |
| Processors and GPUs | Billions of transistors act as electronic switches; GPUs process data in parallel for graphics and artificial intelligence |
| Network cables | UTP (unshielded), FTP (overall foil), STP (shielded per pair and overall); single-mode and multimode optical fibre |
| Wi-Fi | 2.4 GHz reaches further and is more crowded; 5 GHz is faster and reaches less |

</details>

<details>
<summary><b>Term 2: Linux administration and Bash scripting</b></summary>

| Topic | Key idea |
| --- | --- |
| Files and filters | Core commands (`ls`, `cd`, `mkdir`, `touch`, `rm`, `mv`) and text processing with pipes combining `cat`, `grep`, `awk`, `sort`, `wc` and `uniq` |
| Processes | Monitoring with `ps aux`, selecting columns and sorting by CPU or memory use |
| Permissions | Users, groups and access control with octal values (read 4, write 2, execute 1) and `chmod` and `chown` |
| Scripts (`.sh`) | Interactive menus with `while true` loops, `if-else` conditions, path validation and Bash functions |

</details>

<details>
<summary><b>Term 3: servers, deployment and networks</b></summary>

| Topic | Key idea |
| --- | --- |
| SSH (port 22) | Asymmetric cryptography: the public key on the server (`~/.ssh/authorized_keys`) and the private key on the client |
| AWS and security | Ubuntu instances, an Elastic IP so DNS keeps working after the instance stops and starts, and security groups as firewalls |
| NGINX | Server blocks in `/etc/nginx/sites-available/`, symbolic links in `/etc/nginx/sites-enabled/` and regular expressions for wildcard subdomains |
| DNS | Name resolution with `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX` (mail) and wildcard records |

</details>

---

## Stack

| Area | Tools |
| --- | --- |
| Operating systems | Linux (Ubuntu Server and console distributions), Windows |
| Networks | TCP/IP, SSH, HTTP and HTTPS, DNS, IP addressing |
| Automation | Bash scripting, the GNU/Linux CLI, SFTP and SCP |
| Web servers | NGINX, Certbot (SSL/TLS) |
| Cloud | Amazon Web Services (AWS) |

---

## Maintainer

| | Name | GitHub | Role |
| --- | --- | --- | --- |
| <img src="https://github.com/joseantoniopastorrivera-dev.png?size=120" width="60" height="60" alt="José Antonio Pastor Rivera"> | **José Antonio Pastor Rivera** | [@joseantoniopastorrivera-dev](https://github.com/joseantoniopastorrivera-dev) | Creator |

&copy; 2025-2026 José Antonio Pastor Rivera, IES Isidra de Guzmán (DAM).

# Linux-Fundamentals – Complete Guide

## Overview

This repository documents the essential Linux fundamentals required for cybersecurity, ethical hacking, and system administration. It covers basic to intermediate commands, file management, permissions, networking, and process control.

Author-

Amarjeet Singh
Cybersecurity & Ethical Hacking Learner

---

##  1. Basic Linux Commands

###  Navigation

* `pwd` – Show current directory
* `ls` – List files
* `cd <dir>` – Change directory
* `cd ..` – Move up one directory

###  File Operations

* `touch file.txt` – Create file
* `mkdir folder` – Create directory
* `cp file1 file2` – Copy file
* `mv file1 file2` – Move/rename file
* `rm file.txt` – Delete file
* `rm -r folder` – Delete directory

---

##  2. File Viewing & Editing

* `cat file.txt` – View content
* `less file.txt` – Scroll view
* `head file.txt` – First lines
* `tail file.txt` – Last lines
* `nano file.txt` – Edit file

---

##  3. File Permissions

###  Permission Types

* `r` – Read
* `w` – Write
* `x` – Execute

###  Commands

* `chmod +777 file` – Change permissions
* `Sudo chown user(kali) file.txt` – Change ownership

---

##  4. Process Management

* `ps` – Show processes
* `top` – Real-time processes
* `kill <pid>` – Kill process
* `htop` – Advanced monitor (if installed)

---

##  5. Networking Basics

* `ifconfig` / `ip a` – Show IP
* `ping google.com` – Test connectivity

---

## 6. Package Management (Debian/Kali)

* `sudo apt update` – Update packages
* `sudo apt upgrade` – Upgrade system
* `sudo apt install <pkg>` – Install package
* `sudo apt remove <pkg>` – Remove package

---

##  7. Searching & Filtering

* `find / -name file.txt` – Find file
* `grep "text" file.txt` – Search text
* `history` – Command history

---

##  8. Redirection & Pipes

* `>` – Overwrite output
* `>>` – Append output
* `|` – Pipe output

Example:

```bash
cat file.txt | grep hello
```

---

##  9. User Management

* `whoami` – Current user
* `adduser user` – Add user
* `sudo passwd user` – Change password
* `sudo su` – Run as root

---

##  10. Important Directories

* `/home` – User files
* `/etc` – Config files
* `/var` – Logs
* `/bin` – Essential binaries
* `/root` – Root user

---

##  11. Cybersecurity Relevance

* Used for penetration testing (Kali Linux)
* Essential for enumeration & exploitation
* Required for tools like Nmap, Burp Suite, Metasploit

---

##  12. Conclusion

Linux fundamentals are the backbone of cybersecurity. Mastering these commands helps in real-world hacking labs, CTFs, and professional security roles.


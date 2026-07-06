# Vortex Tech Cyber Security Internship — Week 2

## Hands-On with Basic Security Tools

**Name:** Hammad Rauf
**Track:** Cyber Security Internship
**Week:** 2 of 4

---

## 📌 Overview

This repository contains my Week 2 submission for the Vortex Tech Cyber Security
Internship. The task focused on moving from theory into practice by building and
using two foundational security tools:

1. A **Password Strength Checker** written in Python
2. A basic, legal **network port scan** using Nmap, performed only on my own
   local machine (localhost)

---

## 📂 Repository Structure

```
vortextech-cybersec-week2/
│
├── password_checker.py     # Python script: password strength evaluator
├── Week2_Report.pdf         # Full write-up: logic, test cases, scan results, reflection
└── README.md                # This file
```

---

## 🔐 Password Strength Checker

`password_checker.py` evaluates a password against several security checks:

| Check              | Requirement                                  |
|---------------------|-----------------------------------------------|
| Length              | At least 8 characters                        |
| Uppercase           | At least one capital letter                  |
| Lowercase           | At least one lowercase letter                |
| Number              | At least one numeric digit                   |
| Special Character   | At least one symbol such as `@ # $ % & !`    |
| Common Password     | Rejects known weak passwords (e.g. `123456`, `password`, `qwerty`) |

Based on how many checks pass, the script rates the password as **Very Weak**,
**Weak**, **Medium**, or **Strong**, and prints suggestions for improvement.

### How to Run

```bash
python password_checker.py
```

You will be prompted to enter a password, and the script will print its
strength rating along with suggestions (if any).

### Example

```
Enter Password: hello123

Password Strength: Medium

Suggestions:
- Add at least one uppercase letter.
- Add at least one special character.
```

---

## 🌐 Port Scanning with Nmap

A basic scan was performed on my own local machine only, using:

```bash
nmap localhost
```

or

```bash
nmap 127.0.0.1
```

### Sample Result

```
PORT      STATE  SERVICE
135/tcp   open   msrpc
445/tcp   open   microsoft-ds
7680/tcp  open   pando-pub
```

| Port | Service                              | Purpose                                             |
|------|----------------------------------------|-----------------------------------------------------|
| 135  | Microsoft RPC                          | Communication between Windows services/apps         |
| 445  | Microsoft-DS (SMB)                     | Windows file and printer sharing                     |
| 7680 | Windows Update Delivery Optimization   | Sharing Windows update files across devices          |

> ⚠️ **Note:** Only localhost was scanned. No third-party network or device
> was scanned, in line with responsible and legal security testing practice.

---

## 🧠 Reflection

This exercise reinforced how weak passwords and unnecessarily open ports both
represent real, exploitable risks — weak passwords make unauthorized access
easier, while unmonitored open ports expose systems to reconnaissance and
potential attack. Full details are documented in `Week2_Report.pdf`.

---

## 📄 Full Report

See [`Week2_Report.pdf`](./Week2_Report.pdf) for the complete write-up,
including test cases, sample outputs, scan analysis, and reflection.

---

## 📚 References

- [OWASP Password Security Guidelines](https://owasp.org)
- [Nmap Official Documentation](https://nmap.org)
- [Python Official Documentation](https://docs.python.org/3/)
- [Microsoft Security Documentation](https://learn.microsoft.com/security)

---

*Vortex Tech Internship Program · 2026*

# Project 2 — Password Security & Cracking Analysis

## Overview

Password Security and Cracking Analysis focuses on evaluating password
strength and demonstrating how weak passwords can be compromised using
ethical hacking techniques. This project highlights the importance of
strong authentication mechanisms.

This engagement was performed entirely against **locally created test
data** in an isolated Kali Linux environment — a custom wordlist of common
weak passwords, hashed with OpenSSL and cracked with John the Ripper. No
real user accounts or production systems were involved.

## What This Project Covers

- ✅ **Well-organized** — password data, hashing method, and attack technique are clearly structured ([`wordlists/`](./wordlists), [`hashes/`](./hashes))
- ✅ **Ethically safe** — all testing performed on self-generated test data only, never real credentials
- ✅ **Insight-oriented** — analysis of exactly which password patterns are weak and why ([`report/`](./report), Section 6 & 9)
- ✅ **Clearly explained** — cracking time results plus an illustrative brute-force time table showing what makes a password strong (Section 8–9 of the report)
- ✅ **Reusable** — wordlist and hashing steps are simple, swappable commands; new candidate passwords or rule sets can be dropped in and re-run

## Folder Structure

```
project-2-password-security-cracking/
├── README.md                                        ← this file
├── report/
│   └── Password_Security_Cracking_Report.docx        ← full write-up (12 sections)
├── wordlists/
│   └── file1_candidate_passwords.txt                 ← custom weak-password test set
├── hashes/
│   └── file2_md5crypt_hashes.txt                      ← openssl passwd -1 output
├── cracking-results/
│   └── john_the_ripper_session.txt                    ← full John the Ripper console log
└── screenshots/
    └── (terminal screenshots from the walkthrough)
```

## Methodology

1. **Wordlist Creation** — built `file1.txt`, a small set of common weak passwords (admin, admin123, daniel, monkey, babygirl, and a blank entry)
2. **Hash Generation** — `openssl passwd -1 -in file1.txt > file2.txt` to generate MD5-crypt ($1$) hashes, simulating a Linux shadow-file entry
3. **Dictionary Attack** — `john --wordlist=/usr/share/wordlists/rockyou.txt file2.txt`
4. **Analysis & Reporting** — measured crack time, identified the weakness pattern per password, and compared against brute-force theory for stronger passwords

## Key Results

| Metric | Result |
|---|---|
| Hashes cracked | 6 / 6 (100%) |
| Time to crack all hashes | < 1 second |
| Hash algorithm | MD5-crypt ($1$, salted) |
| Cracking method | Dictionary attack (rockyou.txt) |

Full details, the weak-password breakdown, and the illustrative brute-force
time table (showing why 12+ character random passwords are effectively
uncrackable) are in
[`report/Password_Security_Cracking_Report.docx`](./report/Password_Security_Cracking_Report.docx).

## Tools Used

- Kali Linux 2026.1
- OpenSSL (`passwd -1`)
- John the Ripper
- rockyou.txt (public breach-derived wordlist, bundled with Kali)

## How to Reproduce

```bash
# 1. Create a candidate password wordlist
nano file1.txt

# 2. Generate MD5-crypt hashes from the wordlist
openssl passwd -1 -in file1.txt > file2.txt

# 3. Run John the Ripper against the hashes using rockyou.txt
john --wordlist=/usr/share/wordlists/rockyou.txt file2.txt

# 4. Show cracked results
john --show file2.txt
```

## Disclaimer

Performed strictly against locally generated, synthetic test data for
educational purposes. No real credentials, accounts, or systems were
targeted.

# Password Security & Cracking Simulation

**Author:** Olanrewaju Emmanuel Okedele  

---

## Project Objective
This project demonstrates how weak passwords can be easily cracked using common password-cracking tools and techniques. It emphasizes the importance of strong password selection, proper hashing, and defensive cybersecurity practices.

---

## Goal
To show how weak passwords, when hashed with unsalted SHA-256, are highly vulnerable to offline attacks. The project simulates dictionary-based password-cracking using John the Ripper and demonstrates risks of poor password hygiene.

---

## Repository Structure

password-security-simulation/ ├── README.md ├── hashes/ │   └── weak_passwords_hashes.txt ├── wordlists/ │   └── common_passwords.txt ├── scripts/ │   ├── generate_hashes.sh │   └── crack_passwords.sh │   ├── hash_generation.png │   ├── john_execution.png │   └── cracked_passwords.png └── docs/ └── report.pdf

- **`hashes/`** – stores the hashed passwords (`weak_passwords_hashes.txt`).
- **`wordlists/`** – contains password lists for dictionary attacks (`common_passwords.txt`).
- **`scripts/`** – scripts for hash generation and cracking.
- **`screenshots/`** – visual documentation of lab steps.
- **`docs/`** – optional PDF or detailed report.

---

## Tools Used

- **Ubuntu Linux (24.04 LTS)** – stable OS for security testing.
- **John the Ripper (Jumbo Edition)** – offline password cracking.
- **OpenSSL** – hash generation (SHA-256).
- **GNU Bash Shell** – scripting and automation.
- **Core Linux Utilities** (`cat`, `cut`, `echo`) – text processing.
- **Git** – source control and tool compilation.
- **Build-Essential (GCC & Make)** – compiling John the Ripper from source.

---

## Tasks Performed

1. **Laboratory Setup** – isolated environment for safe testing.
2. **Weak Password Selection** – common passwords used for testing.
3. **Hash Generation** – created SHA-256 hashes using OpenSSL.
4. **Hash File Preparation** – formatted hashes for John the Ripper.
5. **Password Cracking** – dictionary-based attack with John the Ripper.
6. **Verification** – confirmed cracked passwords.
7. **Troubleshooting** – resolved formatting errors and tool issues.
8. **Documentation** – recorded observations, results, and security lessons.

---

## Weak Passwords Used

- `password123`
- `letmein`
- `qwerty`
- `admin`

---

## Hashing Method

**SHA-256 (Unsalted)**  

Unsalted SHA-256 hashes of weak passwords were extremely vulnerable to dictionary attacks.

#!/bin/bash

# Generate SHA256 hashes from a list of passwords
INPUT_FILE="../wordlists/common_passwords.txt"
OUTPUT_FILE="../hashes/weak_passwords_hashes.txt"

> $OUTPUT_FILE  # clear file if it exists

while read -r password; do
    echo -n "$password" | openssl dgst -sha256 | awk '{print $2}' >> $OUTPUT_FILE
done < $INPUT_FILE

echo "Hashes generated in $OUTPUT_FILE"

---

## Cracking Attempt Description

- **Tool:** John the Ripper  
- **Method:** Dictionary-based attack  
- **Process:**  
  1. John generated SHA-256 hashes from a wordlist.
  2. Each generated hash was compared against target hashes.
  3. Matching hashes revealed the plaintext password.  

**Challenges:** Initial hash formatting inconsistencies were fixed by converting to raw hex and specifying `Raw-SHA256`.  

**Result:** All weak passwords were successfully cracked in a short time, demonstrating low resistance of common passwords to offline attacks.

---

## Key Takeaways

- Weak passwords are easily compromised offline.
- Unsalted SHA-256 is insufficient for secure storage.
- Use **salting and key-stretching** (bcrypt, scrypt, Argon2) for stronger security.
- Proper configuration of security tools is essential for accurate testing.

---

## Scripts

### Generate Hashes
```bash
bash scripts/generate_hashes.sh

### Crack Passwords
'''bash 
scripts/crack_passwords.sh

#!/bin/bash

# Crack SHA256 hashes using John the Ripper
HASH_FILE="../hashes/weak_passwords_hashes.txt"
WORDLIST="../wordlists/common_passwords.txt"

john --format=Raw-SHA256 --wordlist=$WORDLIST $HASH_FILE
john --show $HASH_FILE

<<<<<<< HEAD
---
=======

### Screenshots 

## 🔐 Password Hashing Process

![SHA-256 hashing example](screenshots/hashing.png)

## 💥 Password Cracking with Hashcat

![Hashcat cracking process](screenshots/hashcat-crack.png)

![Cracked password results](screenshots/hashcat-results.png)

<p align="center">
  <img src="screenshots/hashing.png" width="45%">
  <img src="screenshots/hashcat-crack.png" width="45%">
</p>
>>>>>>> 85f8c57 (Update README with screenshots)

### License
This project is licensed under the MIT lincense.



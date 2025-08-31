# Offline Password-Cracking Lab (Kali VM)

## Summary
This lab demonstrates offline password cracking using John the Ripper on self-generated password hashes. The goal is to show how different hash types affect the speed and success of cracking attempts.  

## Tools
- Kali Linux 
- John the Ripper 
- rockyou.txt wordlist 
- OpenSSL 

## Hash Dataset
Four types of hashes were generated for practice: 

| Hash Type | Sample Password | Notes |
|-----------|----------------|-------|
| MD5       | password       | Quick to crack; simple unsalted hash |
| SHA1      | letmein        | Quick to crack; slightly stronger than MD5 |
| SHA512-crypt ($6$) | Summer2024! | Took ~26 minutes to crack with a common password; demonstrates realistic /etc/shadow-style hashing |
| bcrypt ($2b$) | Coffee!234 | Extremely slow with dictionary attack; not cracked during the short run; shows modern strong hashing limits |

**Purpose:** Using multiple hash types illustrates how unsalted/fast hashes are vulnerable while slow hashes like bcrypt are resistant.  

## Method
1. **Generate hashes** using OpenSSL: 
   - MD5 & SHA1 via `md5sum` and `sha1sum` 
   - SHA512-crypt via `openssl passwd -6` 
   - bcrypt via `mkpasswd -m bcrypt` 

2. **Crack hashes with John the Ripper** using the `rockyou.txt` wordlist: 
   ```bash
   john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt md5.txt
   john --wordlist=/usr/share/wordlists/rockyou.txt sha1.txt
   john --wordlist=/usr/share/wordlists/rockyou.txt sha512crypt.txt
   john --format=bcrypt --wordlist=/usr/share/wordlists/rockyou.txt bcrypt.txt
## Results
- MD5/SHA1 cracked almost instantly
- SHA512-crypt ended up ended the session, not able to crack after some time
- bcrypt never cracked, demonstrating the strength of slow hashing

## Lessons Learned
- Unsalted or fast hashes are easily compromised
- SHA512-crypt adds protection via salting and complexity, but common passwords are still vulnerable
- bcrypt is designed to resist brute-force attacks, emphasizing the importance of using strong, slow hash algorithms
- Using multiple hash types illustrates real-word differences in password security
## Ethics
- All hashes were self-generated. No real accounts or systems were targeted. This lab is purely for my learning and protfolio purposes.


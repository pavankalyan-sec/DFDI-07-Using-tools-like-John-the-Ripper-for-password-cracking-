# Using-tools-like-John-the-Ripper-for-password-cracking
# Name: Pavan Kalyan P
# Reg No: 212225240104
## AIM:
To crack password hashes using John the Ripper in Kali Linux.
## REQUIREMENTS:
- **Operating System:** Kali Linux / Ubuntu / Windows (with JtR binaries)
- **Tools:**
    - John the Ripper (Community/Pro version)
    - Hash generating tools (e.g., openssl, unshadow)
- **Test Data:**
    - /etc/shadow file (Linux hashed passwords)
    - Custom password-protected file (ZIP, RAR, etc.)
## ARCHITECTURE DIAGRAM:
```mermaid
flowchart TD
    A[Password Protected File / Hash] --> B[John the Ripper]
    B --> C[Select Attack Mode: Dictionary or Brute Force]
    C --> D[Load Wordlist / Charset Rules]
    D --> E[Password Cracking Process]
    E --> F[Recovered Passwords]
```
## DESIGN STEPS:
### Step 1: Install John the Ripper
```bash
sudo apt update
sudo apt install john -y
```

### Step 2: Prepare Hash File
- Extract hashes (Linux example):
```
unshadow /etc/passwd /etc/shadow > myhashes.txt
```
- For a ZIP file:
```
zip2john secret.zip > ziphash.txt
```
### Step 3: Run John the Ripper
- Dictionary Attack:
```
john --wordlist=/usr/share/wordlists/rockyou.txt myhashes.txt
```
- Brute Force (Incremental Mode):
```
john --incremental myhashes.txt
```
### Step 4: Show Cracked Passwords
```
john --show myhashes.txt
```
## PROGRAM:
1. **Hash Extraction** – Obtain password hashes from system files or encrypted archives.
2. **Attack Mode Selection** – Choose between dictionary, brute force, or hybrid.
3. **Cracking Phase** – John the Ripper runs through candidate passwords.
4. **Password Recovery** – Successfully cracked passwords are displayed.

## OUTPUT:
# Cracked Passwords from Hash File
<img width="1035" height="600" alt="image" src="https://github.com/user-attachments/assets/3281129d-bf88-4962-9285-235bb6243a04" />


# Create a txt file
<img width="870" height="817" alt="image" src="https://github.com/user-attachments/assets/1db63b6e-c172-4ad0-a2c0-cf00c5c90c48" />

# Create a Password-Protected ZIP File

<img width="475" height="300" alt="image" src="https://github.com/user-attachments/assets/117186d5-da3c-4ace-b703-27a53ebb6488" />

# Open John-The-Ripper Tool

<img width="632" height="366" alt="image" src="https://github.com/user-attachments/assets/e0521753-7517-49cc-a731-9c97c0694c91" />

<img width="1042" height="178" alt="image" src="https://github.com/user-attachments/assets/4462c434-e9e5-4b8b-8245-f1da5cb3ae07" />

# Generate Hash Using zip2john

<img width="1033" height="66" alt="image" src="https://github.com/user-attachments/assets/76218764-9226-4139-a381-c18712d396dd" />


# cat hash.txt
<img width="1041" height="38" alt="image" src="https://github.com/user-attachments/assets/819d8658-1b90-4460-9f64-8f2ef82cc07a" />
<img width="337" height="77" alt="image" src="https://github.com/user-attachments/assets/35b029dc-8583-44c1-826a-b02920f44b50" />


## RESULT:
The password hashes were successfully cracked using John the Ripper.


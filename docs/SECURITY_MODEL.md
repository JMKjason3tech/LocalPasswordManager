# Local Password Manager - Security Model

## 1. Security Objective

Protect saved credentials against unauthorized access, accidental exposure, and unauthorized modification.

## 2. Master Password

- The master password unlocks the vault.
- It must never be stored as plaintext.
- It must be processed using a suitable password-based key derivation function.
- The application must not log or expose it.

## 4. Vault Encryption
- Vault data must be encrypted before being written to persisistent storage.
- Encryption must provide authenticated integrity protection
- Cryptographic nonces must be generated and managed correctly
- No Custom Encryption algorithm will be developed.

## 5. Local Data Protection

- Database access must be restricted to the trusted application layer.
- Plaintext credentials must not be writtten as disk.
- Sensitive temporary data must be handled carefully.
- Database and backup files must be excluded from Git.

## 6. Threats to Consider

- Unauthorized access to the computer.
- Theft or copying of the vault database
- Weak master passwords.
- Malware running under the user's account.
- Accidental exposure through logs or clipboard contents.
- Corrupted or modified back files.

## 7. Development safety

Only dummy credentials will be used during devlopment.

Production use wil require security testing, review of the cryptographic implementation, and backup and recovery validation.



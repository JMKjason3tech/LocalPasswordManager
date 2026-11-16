# Local Password Manager - Project Requirements

## 1. Purpose

Develop and offline-first desktop password manager that allows users to securely manage their credentials locally.

## 2. User and Vault Management

- The user must be able to initialise a password vault.
- The Vault must be protected by a master password.
- The user must be able to unlock and lock the vault.
- The application must automatically lock after a configurable period of inactivity.

## 3. Credential Management

The user must be able to:

- Add a credential.
- View a saved credential after unlocking the vault.
- Edit a credential.
- Delete a credential.
- Search saved credentials.
- Organize credentials into categories.

Each credential may contain:

- Website or application name.
- Website URL.
- Username or email address.
- Password.
- Notes.
- Category.
- Creation date.
- Last modified date.

## 4. Password Generator

The application must support:

- Configurable password length.
- uppercase letters.
- Lowercase letters.
- Numbers.
- Special characters.
- Cryptographically secure random generation.

## 5. Security Requirements

- Stored credentials must be encrypted.
- The master password must never be stored as plaintext.
- Password-based key derivation must use an established secure algorithm.
- Encrypted data must have integrity protection.
- Sensitive information must not appear in application logs.
- Real credentials must not be used during development.

## 6. Backup and Recovery

- The user must be able to create encrypted backups.
- Backups must not expose plaintext credentials.
- The application must provide a documented recory procedure.
- Backup restoration must be tested.


## 7. Application Behaviour

- The application must operate without requiring a cloud account.
- The vault must remain accessible offline.
- The application must handle invalid input safely.
- Errors must not expose sensitive information.

## 8. Testing Requirements

- Test vault creation and unlocking.
- Test credential creation, editing and deletion.
- Test encryption and decryption.
- Test incorrect master passwords.
- Test automatic locking.
- Test backup creation and restoration.
- Test corrupted or modified vault data.

## 9. Development Restrictions

- Never invent custom encryption algorithms.
- Use established cryptographic libraries.
- Do not store real passwords during development.
- Do not claim the application is production-secure without appropriate security testing and review.
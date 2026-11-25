# Backups and Moving to a New Mac

**Backups** (Settings › Backup)
- **Backup**: a folder with your database and attachments, checked with SHA-256.
- **Encrypted Backup**: a single `.workbasebackup` file protected by your password (AES-256-GCM). Vault secrets are included only if you choose so after Touch ID. A forgotten password can't be recovered.
- **Automatic daily backups** can be turned on, with a number of copies to keep.

**Moving to a new Mac**
1. On the old Mac: Settings › Backup › Encrypted Backup (include vault secrets if you need them).
2. Install WorkBase on the new Mac from the App Store with the same Apple ID (no extra cost).
3. On the new Mac: Settings › Backup › **Restore from Backup…**, and choose the file.

The Keychain isn't copied by normal backups, which is why vault secrets need the encrypted backup option.

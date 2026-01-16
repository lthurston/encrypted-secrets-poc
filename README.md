# Encrypted Secrets POC

A proof of concept tool for securely editing encrypted secret files using GPG. This project demonstrates how to safely edit encrypted files by temporarily decrypting them, opening them in your preferred editor, and automatically re-encrypting them after editing.

**The `bin/edit-secrets` script can be copied to any project** to enable secure storage of secrets in version control repositories. By encrypting sensitive files before committing them, you can safely store secrets in Git while keeping the encryption key out of the repository (via `.gitignore`).

## Features

- 🔐 Encrypt and decrypt files using GPG symmetric encryption
- ✏️ Edit encrypted files transparently using your preferred editor
- 🛡️ Automatic cleanup of temporary plaintext files
- 🔑 Passphrase-based encryption via environment variables

## Prerequisites

- `gpg` (GNU Privacy Guard) installed on your system
- `bash` shell
- A text editor (defaults to `vi`, can be customized via `EDITOR` environment variable)

## Setup

### For This Project

1. **Create a `.env` file** in the project root with your encryption passphrase:

   ```bash
   echo "FILE_ENCRYPTION_KEY=your-secure-passphrase-here" > .env
   ```

   **Important**: Ensure `.env` is in your `.gitignore` file to prevent committing your encryption key to version control.

2. **Make the script executable** (if not already):

   ```bash
   chmod +x bin/edit-secrets
   ```

### Using in Other Projects

The `bin/edit-secrets` script is portable and can be copied to any project where you want to store encrypted secrets:

1. **Copy the script** to your project:
   ```bash
   cp bin/edit-secrets /path/to/your/project/bin/
   ```

2. **Create a `.env` file** in your project root with your encryption passphrase (same as above)

3. **Create a `secrets/` directory** (or any directory of your choice) to store encrypted files:
   ```bash
   mkdir -p secrets
   ```

4. **Ensure `.env` is in `.gitignore`** so your encryption key is never committed

5. **Commit encrypted secret files** (`.ecr` files) to your repository - they're safe since they're encrypted

This allows you to safely store secrets in version control while keeping the decryption key local to each developer's machine.

## Usage

Edit an encrypted file:

```bash
./bin/edit-secrets secrets/secret-file-example.txt.ecr
```

Or specify a custom editor:

```bash
EDITOR=nano ./bin/edit-secrets secrets/secret-file-example.txt.ecr
```

If the encrypted file doesn't exist, the script will create it with default content.

## How It Works

1. **Decryption**: The script decrypts the encrypted file into a temporary file in `/tmp`
2. **Editing**: Opens the temporary plaintext file in your preferred editor
3. **Re-encryption**: After you save and close the editor, the script automatically re-encrypts the temporary file back to the original encrypted file
4. **Cleanup**: The temporary plaintext file is automatically removed, even if the script is interrupted

The script uses `trap` to ensure cleanup happens on exit, interruption (Ctrl+C), or termination signals.

## Security Considerations

- ⚠️ **Never commit `.env` files** containing encryption keys to version control
- ⚠️ The plaintext content exists temporarily in `/tmp` during editing
- ⚠️ This is a proof of concept; for production use, consider additional security measures
- ✅ The script automatically cleans up temporary files on exit
- ✅ Uses GPG's symmetric encryption with a passphrase stored in environment variables

## Project Structure

```
encrypted-secrets-poc/
├── bin/
│   └── edit-secrets          # Main script for editing encrypted files
├── secrets/
│   └── secret-file-example.txt.ecr  # Example encrypted file
└── README.md                 # This file
```

## Example Workflow

1. Create a new encrypted secret file:
   ```bash
   ./bin/edit-secrets secrets/my-secret.txt.ecr
   ```

2. Edit the content in your editor and save

3. The file is automatically re-encrypted when you exit the editor

4. To view the encrypted file later, run the same command again

## License

This is a proof of concept project. Use at your own discretion.

"""# Secure File Encryptor

## Overview
This utility provides symmetric encryption for files using the Python `cryptography` library.

## Usage Instructions

### 1. Requirements
Install the necessary dependency:
```bash
pip install cryptography
```

### 2. Basic Commands
- **Generate a Key**: 
  ```python
  generate_key()
  ```
  This creates a file named `secret.key`.

- **Encrypt a File**:
  ```python
  key = load_key()
  encrypt_file('your_file.txt', key)
  ```

- **Decrypt a File**:
  ```python
  key = load_key()
  decrypt_file('your_file.txt', key)
  ```

## Security Warning
Always keep your `secret.key` safe. If the key is lost, the encrypted data cannot be recovered."""

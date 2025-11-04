# GitHub-Tricks
---
### Remove the need to provide credentials every time with GitHub
To configure a Raspberry Pi to interact with GitHub without repeatedly asking for credentials, the recommended method involves using SSH keys for authentication instead of HTTPS with personal access tokens.

1. Generate SSH Keys on your Raspberry Pi:
Open a terminal on your Raspberry Pi and execute the following command:

```ssh-keygen -t ed25519 -C "your_email@example.com"```

Replace "your_email@example.com" with the email address associated with your GitHub account. You will be prompted to choose a file path and an optional passphrase. For convenience in this context, you can press Enter to accept the default file path and leave the passphrase empty.

3. Add your SSH Public Key to GitHub:
Display your public key.

```cat ~/.ssh/id_ed25519.pub```

- Copy the entire output, starting with ssh-ed25519 and ending with your email address.
- Navigate to your GitHub account settings in a web browser.
- Go to "SSH and GPG keys" and click "New SSH key" or "Add SSH key."
- Provide a descriptive title for your key (e.g., "Raspberry Pi") and paste the copied public key into the "Key" field.
- Click "Add SSH key."

# Security policy

Alpha accepts reports for the current closed beta, **v1.0.0-beta.1**. Older builds may require an upgrade before a fix can be reproduced.

## Report privately

Use [GitHub private vulnerability reporting](https://github.com/sandro170/spts-guardian-by-alpha/security/advisories/new) if it is enabled. If unavailable, contact Alpha through the private channel that supplied your beta invitation. Do not post the details in an issue, discussion or public attachment.

Include the version, Windows edition, affected component, expected behavior, impact and a minimal reproduction using disposable data. Remove usernames, local paths, account identifiers, screenshots, secrets and raw databases. Do not use another person’s account or data.

## If something is wrong

- Unexpected automated input — press the emergency key (F9 by default), close Guardian and verify the selected game window.
- Exposed webhook — revoke or replace it in Discord, review queued deliveries and remove any leaked copies. Do not send the URL to maintainers.
- Unexpected download or hash mismatch — do not run it. Confirm the release and expected digest with Alpha through a separate trusted channel.

The installer and portable build are unsigned. Checksums help detect changes but are not signatures. Online updates are disabled. No automatic installation is enabled in this beta.

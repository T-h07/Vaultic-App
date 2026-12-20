<div align="center">

# VAULTIC

**Private by design.**

An offline password manager for Windows. Your vault stays on your PC,  
and a physical USB drive is part of every normal unlock.

[**Windows releases**](https://github.com/T-h07/Vaultic-App/releases) · [Getting started](#getting-started) · [Recovery](#recovery) · [Report a bug](https://github.com/T-h07/Vaultic-App/issues)

</div>

> [!WARNING]
> **Experimental · Synthetic data only**  
> VAULTIC has not completed an independent security review. Use made-up entries and test files only. Keep real passwords, keys and recovery codes out of this build.

## How it works

VAULTIC stores your records and attachments in an encrypted local vault. You can create, search and unlock it without a cloud account or internet connection.

| Device | When you use it | What it does |
| --- | --- | --- |
| **Primary USB** | Everyday access | Connect it, enter your passphrase and answer two security questions. Removing it locks the vault. Reconnecting it requires a fresh sign-in. |
| **Master USB** | Emergency recovery | Use it with your separate recovery passphrase to authorize a replacement primary drive. It cannot open the workspace directly. |

Ordinary USB drives are copyable. Treat the key files on each drive as sensitive, and store the master drive separately from the primary.

## Inside the app

- **Workspace** — Organize entries with folders, tags and favorites. Search your vault and keep attachments with the records they belong to.
- **Privacy controls** — Reveal hidden values briefly, clear copied values after a delay and set an inactivity lock.
- **Security Center** — Check vault integrity, review weak or reused passwords and track upcoming expirations.
- **Activity monitoring** — Review file access observed on a configured Windows computer. Coverage depends on Windows auditing. A recorded read alone does not establish tampering.
- **Encrypted backups** — Choose a device-bound backup for local recovery or a portable backup for transfer to another computer.

## Getting started

You’ll need **64-bit Windows 10 (1809 or later) or Windows 11** on an Intel or AMD PC and **two separate USB drives** for a new vault.

1. Open [Releases](https://github.com/T-h07/Vaultic-App/releases) and review the version’s notes and known limitations.
2. Under **Assets**, look for `VAULTIC-Setup-x64.exe`. If no installer is listed, there is no public build available there yet. GitHub’s **Source code** archives contain only this repository’s files.
3. Compare the installer’s SHA-256 hash with the value published for that exact release. Current experimental builds are unsigned. Stop if the values differ.
4. Run Setup for your Windows account, then choose **Create vault**. Follow the prompts to prepare and verify both USB drives.
5. Add a test entry, lock the vault and sign in again with the primary drive. Create an encrypted backup before testing recovery.

<details>
<summary>Check the installer hash in PowerShell</summary>

Open PowerShell in the folder containing the downloaded installer and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\VAULTIC-Setup-x64.exe"
```

Compare the entire `Hash` value with the published SHA-256 value. A matching hash checks that the downloaded file matches the referenced build. It does not verify the publisher’s identity.

</details>

> [!NOTE]
> **Upgrading from OBSCURA?** The installed upgrade from OBSCURA 0.26.0 has not been verified on Windows. Preserve your existing vault, USB packages and backups before upgrading. Some folders and the executable retain the OBSCURA name for compatibility.

## Recovery

If you lose your primary drive, choose **Emergency recovery** and follow the prompts with your master USB, recovery passphrase and a replacement drive. Verify the new primary drive before relying on it.

Keep encrypted backups separate from both drives. A backup preserves vault data, but you still need the authentication material required by that backup. If you lose every valid unlock and recovery path, the developer cannot restore access.

## About this repository

This is VAULTIC’s **official public distribution repository**. It hosts the Windows installer through GitHub Releases and provides installation and recovery guidance. The application source code and development history are maintained privately under the project’s security and distribution policy.

For general bugs, [open an issue](https://github.com/T-h07/Vaultic-App/issues) with your Windows version, VAULTIC version and steps to reproduce using synthetic data. **Never post vaults, USB key files, credentials or sensitive logs.**

---

Developed by [Taulant Haxhiu](https://github.com/T-h07)

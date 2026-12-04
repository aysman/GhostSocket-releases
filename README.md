# GhostSocket

**GhostSocket** is a native macOS multi-protocol remote connection manager built for system administrators and network engineers who want the familiar connection tree, panels, and password management of **mRemoteNG** on Apple Silicon and Intel Macs.

---

## What is GhostSocket used for?

GhostSocket consolidates daily remote administration across mixed Windows, Linux, and network infrastructure into a single native macOS workspace:

* **Multi-Protocol Terminal & Desktop Sessions:** Connect via **SSH**, **RDP**, **SFTP**, **Telnet**, and embedded **HTTP/HTTPS** (for router, switch, iLO/iDRAC, and firewall web interfaces) inside a tabbed, multi-panel layout.
* **Direct `confCons.xml` Compatibility:** Open, edit, and save **mRemoteNG** connection trees (`confCons.xml` schemas 2.6–2.9, including encrypted files) with full folder inheritance, custom icons, drag-and-drop organization, and automatic timestamped backups.
* **Native RDP Client (FreeRDP):** High-DPI Retina scaling, live window resizing, bidirectional clipboard and file copy/paste between macOS Finder and Windows Explorer, Remote Desktop Gateway support, and `.rdp` file / `rdp://` link handling.
* **Hardware-Encrypted Credential Vault:** Store reusable credentials secured by **Apple Secure Enclave (ECIES + AES-256-GCM)** with optional Master Password and **Touch ID** unlock — zero annoying `login.keychain` prompts on startup.
* **Network Engineering Ready:** Built-in compatibility fallback for legacy network hardware (`diffie-hellman-group14-sha1`, `ssh-rsa`), SSH Jump Hosts (`ssh -J`), integrated SFTP file transfers, custom terminal themes, and up to **1,000,000 lines** of scrollback buffer.
* **Automatic Updates:** Built-in **Sparkle** updater checks for new releases and installs updates directly in-app.

---

## Installation

### Option 1: Homebrew (Recommended — no Gatekeeper warning)

Install directly via the official Homebrew Tap:

```bash
brew install --cask aysman/tap/ghostsocket && xattr -cr /Applications/GhostSocket.app
```

To update to the latest release later:

```bash
brew upgrade --cask ghostsocket
```

---

### Option 2: Direct `.dmg` Dwnload

1. Download the latest `GhostSocket-X.Y.Z.dmg` from the [**Releases**](https://github.com/aysman/GhostSocket-releases/releases/latest) page.
1. Open the `.dmg` and drag **GhostSocket.app** into **Applications**.

#### First launch on macOS (Gatekeeper)

Because pre-built releases are ad-hoc signed (without a paid Apple Developer notarization certificate), macOS blocks the first launch when downloaded via a web browser:

1. Try to open **GhostSocket.app** once and click **Done** (*Gotowe*) on the Gatekeeper dialog.
2. Open **System Settings › Privacy & Security** (*Ustawieniea systemowe › Prywatność i ochrona*), scroll down to the **Security** (*Ochrona*) section, and click **Open Anyway** (*OtwórZ mimo to*) next to the GhostSocket notice.
3. Confirm with Touch ID or your macOS password. Subsequent launches and built-in **Sparkle** updates will open directly without prompts.

Alternatively, you can clear the browser quarantine attribute from Terminal:

```bash
xattr -cr /Applications/GhostSocket.app
```

---

## System Requirements

* macOS 14 (Sonoma) or newer (Apple Silicon & Intel).
* Standalone bundle — **no Homebrew or external dependencies required** (FreeRDP, OpenSSL, and Sparkle are bundled inside the app).

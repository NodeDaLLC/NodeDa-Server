# NodeDa Server 1.9.1

On a running **Ubuntu 24.04 or newer** server, open Terminal or connect with `ssh username@server-ip`. Use an Ubuntu account with a password and `sudo` access.

**Back up first.** Setup installs packages and configures Samba, which can interrupt file sharing. Already using NodeDa? Open **Settings → Software Updates** instead.

## Install

Paste this entire block into the **Ubuntu terminal**. It downloads the installer, verifies its signature and starts setup.

```sh
(
  set -e
  sudo apt-get update
  sudo apt-get install -y curl openssl ca-certificates
  base=https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.9.1.20270101.150456
  work=$(mktemp -d)
  cd "$work"
  curl -fsSL --proto '=https' "$base/NodeDa-Server.pyz" -o NodeDa-Server.pyz
  curl -fsSL --proto '=https' "$base/NodeDa-Server.pyz.sig" -o NodeDa-Server.pyz.sig
  cat > nodeda-release.pem <<'KEY'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAs8i2Y03Xj522Zu0DywyTgEvaHnc1wDWjRWOB8QHz03I=
-----END PUBLIC KEY-----
KEY
  openssl pkeyutl -verify -rawin -pubin -inkey nodeda-release.pem \
    -in NodeDa-Server.pyz -sigfile NodeDa-Server.pyz.sig
  sudo sh ./NodeDa-Server.pyz
)
```

1. Choose your server’s local IP address. Press Enter to skip optional integrations and type `y` to install.
2. Open the printed HTTPS address on your local network. Check that the browser’s certificate fingerprint matches the one in Terminal before trusting it.
3. Sign in with your Ubuntu username and password. Open **Settings → Storage** to add drives and shares.

Keep port `8443` and SMB private. Use **Settings → Hostnames & DNS** for remote access.

<details>
<summary>Download and install manually</summary>

Save the [installer](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.9.1.20270101.150456/NodeDa-Server.pyz) and [signature](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.9.1.20270101.150456/NodeDa-Server.pyz.sig) in the same folder on Ubuntu. Open Terminal in that folder and run the following block. Both methods need internet access for Ubuntu packages.

```sh
(
  set -e
  sudo apt-get update
  sudo apt-get install -y openssl ca-certificates
  work=$(mktemp -d)
  cp NodeDa-Server.pyz NodeDa-Server.pyz.sig "$work/"
  cd "$work"
  printf '%s\n' '-----BEGIN PUBLIC KEY-----' 'MCowBQYDK2VwAyEAs8i2Y03Xj522Zu0DywyTgEvaHnc1wDWjRWOB8QHz03I=' '-----END PUBLIC KEY-----' > nodeda-release.pem
  openssl pkeyutl -verify -rawin -pubin -inkey nodeda-release.pem \
    -in NodeDa-Server.pyz -sigfile NodeDa-Server.pyz.sig
  sudo sh ./NodeDa-Server.pyz
)
```

</details>

<details>
<summary>Installation help</summary>

- **Signature check failed?** Download both files from the same release and retry. Never skip verification.
- **Existing Samba configuration?** Setup stops to protect it. Back up your shares and configuration. Only if you want NodeDa to manage Samba, rerun the block with `--accept-samba` added after `sudo sh ./NodeDa-Server.pyz`.
- **Portal unavailable?** Check your server’s local IP, firewall and `sudo systemctl status nodeda-react`. Port 8443 must be available.
- **Missing packages?** Use a supported Ubuntu release with systemd and working Ubuntu repositories, including Universe.

</details>

<details>
<summary>Users, Nextcloud and updates</summary>

- **Settings → Users** manages your Ubuntu and Nextcloud photo. Administrators assign account emails and app access. Direct Ubuntu AccountsService photo and email changes require root. Unassigned Nextcloud profile emails are cleared on sync. Set share permissions separately under **Settings → Storage → Shares**.
- **Settings → Nextcloud** links selected shares and manages Calendar and Contacts. Linked folders use the original files. Back up your pools and `/var/lib/nodeda-cloud`.
- **Settings → Nextcloud → Mail** installs the Mail app. Grant access under **Settings → Users**. Add each mailbox in Nextcloud Mail. For iCloud, use an [Apple app-specific password](https://support.apple.com/en-us/102525). Ask an administrator to set your Ubuntu email to the connected address for Calendar invitations.
- **App Library → Nextcloud Talk** installs calling. Choose **Guest meeting** in Nextcloud and send the link and password separately. Turn off guest access after the call.
- **Settings → Software Updates** manages automatic updates, enabled by default. Enrolled servers should stay on their existing update channel.

</details>

[Release notes and downloads](https://github.com/NodeDaLLC/NodeDa-Server/releases/tag/public-v1.9.1.20270101.150456) · Build `1.9.1.20270101.150456`

# NodeDa Server 1.3

Install NodeDa Server **on a running Ubuntu server** to manage storage, shared folders, accounts, network devices and software updates through a web portal. The installer is free to download and runs on your own hardware. You don't need a NodeDa or GitHub account.

[Download installer](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.3.20261223.155421/NodeDa-Server.pyz) · [Download signature](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.3.20261223.155421/NodeDa-Server.pyz.sig) · [Release notes](https://github.com/NodeDaLLC/NodeDa-Server/releases/tag/public-v1.3.20261223.155421)

## Before you start

- Start with **Ubuntu Server 26.04 LTS** already installed and running, with systemd and the standard Python 3.14. NodeDa installs alongside Ubuntu. It does not install Ubuntu or format your disks during setup.
- Use a local Ubuntu account in the `sudo` group. You'll need its password for web sign-in, even if you use an SSH key. If your account has no password, set one on Ubuntu with `sudo passwd "$USER"`.
- Use a stable private IPv4 address and a trusted LAN. Keep TCP port 8443 available for the portal. Allow access only from your trusted network. Keep the portal and SMB off the public internet.
- Both methods need internet access for Ubuntu packages. The commands use Python 3.14, OpenSSL and, for the SSH download, curl. If needed, run `sudo apt update && sudo apt install python3 openssl curl ca-certificates`.
- Back up your server first. Setup installs system packages, creates local service accounts, configures Samba and starts background services. It can interrupt existing file sharing. If you already manage Samba, review the [existing server notes](#existing-servers) first.

Choose **one** download method. Both use the same signed build, `1.3.20261223.155421`.

## Option 1 — Install over SSH from GitHub

On your computer, replace `username` and `server-ip` with your Ubuntu username and server address.

```sh
ssh username@server-ip
```

At the **Ubuntu prompt**, download the installer and signature into a private temporary directory.

```sh
base=https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.3.20261223.155421
work=$(mktemp -d) && cd "$work" &&
curl -fL "$base/NodeDa-Server.pyz" -o NodeDa-Server.pyz &&
curl -fL "$base/NodeDa-Server.pyz.sig" -o NodeDa-Server.pyz.sig
```

After both downloads finish, [verify and install](#verify-and-install) in the same SSH session.

## Option 2 — Download and install directly

Download the [installer](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.3.20261223.155421/NodeDa-Server.pyz) and its [signature](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.3.20261223.155421/NodeDa-Server.pyz.sig). Keep both filenames unchanged. If you download on another computer, transfer both files to the Ubuntu server using a USB drive or a file transfer tool.

Open a terminal **on the Ubuntu server** in the folder containing both files. For example, if you saved them in Downloads, run `cd ~/Downloads`. SSH is optional for this method.

## Verify and install

Run this block from the folder containing both files. The public key verifies the installer before Ubuntu runs it with administrator privileges.

```sh
cat > nodeda-release.pem <<'KEY'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAs8i2Y03Xj522Zu0DywyTgEvaHnc1wDWjRWOB8QHz03I=
-----END PUBLIC KEY-----
KEY
openssl pkeyutl -verify -rawin -pubin -inkey nodeda-release.pem \
  -in NodeDa-Server.pyz -sigfile NodeDa-Server.pyz.sig &&
sudo /usr/bin/python3 -IB ./NodeDa-Server.pyz
```

If verification fails, stop and download both files again from the same release. Do not bypass the signature check.

1. Confirm the server's LAN address. If multiple addresses appear, choose the one your other devices can reach.
2. Press Enter to skip any optional integrations you don't use. The HTTPS desktop gateway and telemetry fields connect to existing services. WireGuard setup requires an unused `wg0` interface and a reachable endpoint on UDP port 51820.
3. Review the prompt and type `y` to install. Wait until the installer prints the portal URL and SHA-256 certificate fingerprint.
4. Open the printed address, such as `https://server-ip:8443`, from the same LAN. The server generates a local certificate. Compare the browser's certificate fingerprint with the installer output before trusting it. If they differ, stop.
5. Sign in with your Ubuntu username and password. Open **Settings → About NodeDa Server** to confirm the installed build. Configure drives and shares under **Settings → Storage**.

## Software updates

Open **Settings → Software Updates** to check for updates or turn automatic NodeDa Server updates off. They start enabled and run at **3:30 AM server time**. Updates verify the publisher's signature before installation. The portal may briefly restart.

This build supports Ubuntu 26.04 LTS. Ubuntu package updates are separate. Keep the server on this Ubuntu release until a compatible NodeDa build is available for your next OS version.

## Existing servers

- **Existing Samba configuration** — Setup stops if it finds `/etc/samba/smb.conf` on a first installation. Back up the configuration and shares. If you want NodeDa to manage Samba, repeat the verification block with `--accept-samba` appended to the final command. Setup adds an include and can change global Samba behavior.
- **Already running NodeDa** — Use the portal's Software Updates page. Installations on the original enrolled channel should stay on that channel.
- **Change the LAN address or integrations** — Run `sudo /usr/bin/python3 -IB /opt/nodeda-public/current/NodeDa-Server.pyz --configure`. A changed address generates a new certificate. Run this again during the last 30 days of the certificate's one-year lifetime to renew it.
- **Portal won't open** — Check the address, LAN firewall and `sudo systemctl status nodeda-react`. For startup errors, run `sudo journalctl -u nodeda-react -n 50 --no-pager`. Remove personal information before sharing logs.

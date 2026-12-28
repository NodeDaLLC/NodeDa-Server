# NodeDa Server 1.8.12

Install NodeDa Server **on a running Ubuntu server** to manage storage, shared folders, accounts, network devices and software updates through a web portal. The installer is free to download and runs on your own hardware. You don't need a NodeDa or GitHub account.

[Download installer](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.8.12.20261228.134849/NodeDa-Server.pyz) · [Download signature](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.8.12.20261228.134849/NodeDa-Server.pyz.sig) · [Release notes](https://github.com/NodeDaLLC/NodeDa-Server/releases/tag/public-v1.8.12.20261228.134849)

## Users

Open **Settings → Users** over HTTPS. Under **My account**, you can update your profile picture, add or clear a contact email, and change your Ubuntu password. Enter your current password and the new password twice. Sign in again afterward and update saved credentials on your devices. Email is stored locally in NodeDa for contact purposes only. It does not grant access or enable password recovery.

Administrators also see **All users**. Select **Add User** to create an Ubuntu login, or select an existing user to manage their name, email, password and access. Administrator privileges follow Ubuntu’s sudo group. The directory covers local login accounts, excluding root and system services.

Ubuntu account sync runs on startup and about once a minute. **Sync users now** in **Settings → Users** refreshes the directory immediately. Local login accounts appear even before first sign-in. Locked and disabled accounts stay visible to administrators. Contact your administrator to restore access. Removed logins become inactive and existing VPN devices remain assigned for administrator review. Revoke issued VPN profiles separately. Sync does not copy passwords, create VPN profiles or grant file permissions.

## Nextcloud Contacts

Open **Nextcloud → Contacts → Accounts** to see active internal Nextcloud users. Ubuntu administrators can open **Internal directory** in Nextcloud to remove or restore a listing. Removing a listing leaves the Ubuntu account, sign-in and personal contacts intact. The directory excludes example.com email addresses. The update removes unchanged default example cards.

Contacts installs with Nextcloud. Use **Settings → Nextcloud** to control the web app and **Settings → Users → App access** for individual access. Personal address books remain editable.

## Nextcloud Calendar

In **Settings → Nextcloud → Calendar**, an Ubuntu administrator can choose **Everyone in Nextcloud** for all current and future Nextcloud users, or **Selected users** for administrators and individual assignments under **Settings → Users → App access**. Confirm with your Ubuntu password. The first activation downloads Calendar from the Nextcloud app store. Open Nextcloud and select Calendar to create events.

This controls the web app. It does not grant Nextcloud access, share calendars or change CalDAV sync. Turning the web app off preserves calendar data and individual assignments.

## Nextcloud Talk

Enable Nextcloud in **Settings → Nextcloud**, then choose **App Library → Nextcloud Talk → Install** and confirm with your Ubuntu password. Open Talk from the launcher. It uses the same Nextcloud address, session and Ubuntu accounts. Find active users by typing part of their Ubuntu username. Disabling or removing Talk keeps its data. Installation adds the Talk app only. Some networks require a TURN relay for calls, and larger calls may need a separate high-performance backend.

## Internet access for the dashboard, apps and Nextcloud

Internet access starts off. In **Settings → Hostnames & DNS**, add and verify one domain with a public IPv4 A record. Enable dynamic DNS on that name to follow address changes. Leave the existing DDNS timer in charge if one is already configured.

**Choose what your main domain opens.** On a verified domain, pick **Dashboard** (the default choice), an installed app or Nextcloud under **When someone opens this domain, show**. Then choose **Turn on internet access**. New and existing domains stay private until you do this. Opening the dashboard lets anyone on the internet reach its sign-in page, so give every Ubuntu account a strong, unique password. Terminal and Remote Desktop stay on your home network and VPN. If an app is removed or reinstalled, its address turns off instead of switching to the dashboard.

**Connect your VPN with the same domain.** The page shows the VPN address, such as `example.org:51820`, for each WireGuard server. It works whatever the domain shows on the web. Under **Router port forwarding**, choose whether NodeDa forwards that UDP port or you add the rule yourself. Existing VPN device profiles are not changed.

**Open your domain only on the VPN.** Choose **Turn on VPN access** on a domain or app address. VPN devices can then open it while internet access stays off. This needs a WireGuard VPN on this server and a Cloudflare or DuckDNS connection, which NodeDa uses to get a trusted certificate through a temporary DNS record. It works on devices that send all their traffic through the VPN. The VPN profiles made by this installer only reach the server itself, so they can’t use it. Those devices can still open the portal’s local address.

To put an app on the internet, choose **Allow internet access** on the app under **App Library → Installed** or **Settings → App URLs**, or for Nextcloud in its settings. One window takes you through the address, DNS records, router and turning it on, and continues where you stopped. You can also do the same steps in **Hostnames & DNS**:

1. Install an app or enable Nextcloud. Under **App addresses**, choose the app and a unique public name such as `files.example.org`. It points to your verified domain.
2. Add the displayed ownership TXT and a DNS-only CNAME pointing directly to that domain. You can use another domain. At the zone root use a provider with flattening or ALIAS support. A matching IPv4 answer alone cannot prove that a flattened record will follow future changes. Keep both records. For same-zone Cloudflare names you can create them from the portal.
3. Under **Port forwarding**, choose how each app reaches your router. **Set up my router automatically** uses UPnP to forward WAN TCP 443 to this server’s LAN TCP 10443, renews that rule every 15 minutes and removes it when the last app using it is turned off. It never replaces another device’s rule. Choose **I’ll set up my router myself** to add the rule by hand. **Router port forwarding** lists every rule you need, with steps. All web addresses share one rule. The gateway sends each address to the right app port. If Ubuntu’s firewall is active, turning on an app also allows TCP 10443. Keep the portal’s local port (8443) and the apps’ own ports closed on your router. You need a reachable public IPv4 address without carrier-grade NAT or competing HTTPS forwarding. Disable DNS proxying and remove conflicting AAAA records.
4. Choose **Check DNS**, then **Turn on internet access**. The server downloads Caddy on first use and requests HTTPS certificates automatically. Test the public name from another network after issuance. The gateway status alone cannot confirm outside reachability.

Internet app visits require Ubuntu credentials even for LAN guest tools. Administrator-only apps retain that restriction. Nextcloud keeps its Ubuntu sign-in. Use **Turn off internet access** to stop serving an address. Choose **Remove** and delete the provider records when retiring it. DNS checks run about every 15 minutes. After a service restart, use **Check DNS** to refresh its connection immediately.

## Intranet

Administrators can open **Settings → Intranet** to build a team start page using text, images, announcements, buttons, lists and dividers. Choose a color, reorder blocks and preview the result. **Save draft** keeps edits private to administrators. **Publish** replaces the published version. Turn on **Use intranet as the start page** to show it to users with Dashboard access. Changes to the page are server-wide.

The dashboard remains available from the waffle menu and at `/dashboard`. Turn the setting off to restore the dashboard as the start page without deleting either version. The editor supports up to 50 blocks and about 900 KB of page content including compressed images. Save before leaving the editor.

## Apps and pins

Open the waffle button in the top right to show the full-height Apps panel. **Pinned** opens first. Use the pin beside an app in **All** or **Installed** to add it to your personal shortcuts. Unpinning leaves the app installed. Drag pinned tiles or their handles to rearrange them, or focus a handle and use the arrow keys. Pins and their order follow your Ubuntu portal account across browsers. **All** includes built-in pages and installed apps you can access. **Installed** lists only apps installed from App Library.

## App Library

Open **App Library → Catalog** in the administrator launcher. Filter by category or search, choose **Install** and confirm with your Ubuntu password. Only selected apps download. The waffle menu includes installed apps, even when stopped. Select a running shortcut to get its private link, or a stopped shortcut to start it.

| Category | Apps |
| --- | --- |
| Network | Uptime Kuma, OpenSpeedTest, Dashy |
| Finance | Actual Budget |
| Files | PairDrop, OpenFile |
| Design | Excalidraw, draw.io, Mini QR, Mermaid Live |
| Media | Mazanoke, Feishin (requires an existing compatible music server) |
| Documents | BentoPDF, Markdown Viewer |
| Development | IT Tools, Swagger UI, drawDB |
| Utilities | OmniTools |

### App URLs and sign-in

**Settings → App URLs** lets administrators customize the path for each installed app. Paths are unique across the server. Use the displayed link on your trusted network. Signing in through the portal opens a protected app without an additional gateway password. Some third-party apps also have their own accounts.

**Access changes in 1.8.10** apply to existing installations. Ubuntu sign-in is required for all apps. Administrators grant access under **Settings → Users → App access**. Uptime Kuma, Actual Budget, PairDrop, Dashy and Feishin remain administrator-only. Photos, Activity, Comments and Talk apply to every Nextcloud user when enabled. Never forward the portal’s or apps’ local ports. Use **Hostnames & DNS** for internet access.

Tap OpenSpeedTest in Apps or App Library to open it directly in the current tab. OpenSpeedTest runs at `/openspeedtest` on the portal connection, with no extra LAN port. Other app paths redirect to the same hostname on their dedicated HTTPS ports for isolation. Check their certificate fingerprints in App URLs. Use a hostname that reaches the server directly. App settings persist across reinstallations. Restarting a service closes live connections.

Uptime Kuma, Actual Budget and PairDrop run third-party services that can connect to the network. Complete any first-use setup before sharing access. Back up Uptime Kuma and Actual Budget data under `/var/lib/nodeda-apps/<id>/data` with the app stopped before updates. Removal keeps that data. Other apps serve browser files, so save work locally before stopping them. Apps have no server shares mounted by default.

Podman downloads publisher images from Docker Hub or GitHub Container Registry on demand. These third-party downloads are separate from signed NodeDa updates. Review each publisher’s terms and privacy practices before using online features. **Update** refreshes the catalog image, which can be pinned to a compatible release. **Stop** disables automatic startup. **Remove** leaves cached images and browser data intact.

## Before you start

- Start with **Ubuntu 24.04 or newer** already installed and running with systemd. Both LTS and interim releases are eligible. Use a maintained release with working Ubuntu package sources, including Universe. NodeDa installs alongside Ubuntu. It does not install Ubuntu or format your disks during setup.
- Use a local Ubuntu account in the `sudo` group. You'll need its password for web sign-in, even if you use an SSH key. If your account has no password, set one on Ubuntu with `sudo passwd "$USER"`.
- Use a stable private IPv4 address and a trusted LAN. Keep TCP port 8443 available for the portal. Allow access to it only from your trusted network. Never forward port 8443 or SMB on your router. Use **Hostnames & DNS** to open the dashboard to the internet.
- Both methods need internet access for Ubuntu packages. The signed installer installs Python if missing and uses APT to install the portal, file sharing, storage, networking and image processing dependencies. It selects compiled modules for the system Python (3.12–3.15).
- Back up your server first. Setup installs system packages, creates local service accounts, configures Samba and starts background services. It can interrupt existing file sharing. If you already manage Samba, review the [existing server notes](#existing-servers) first.

Choose **one** download method. Both use the same signed build, `1.8.12.20261228.134849`.

## Option 1 — Install over SSH from GitHub

On your computer, replace `username` and `server-ip` with your Ubuntu username and server address.

```sh
ssh username@server-ip
```

At the **Ubuntu prompt**, download the installer and signature into a private temporary directory.

```sh
sudo apt-get update && sudo apt-get install -y curl openssl ca-certificates &&
base=https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.8.12.20261228.134849 &&
work=$(mktemp -d) && cd "$work" &&
curl -fL "$base/NodeDa-Server.pyz" -o NodeDa-Server.pyz &&
curl -fL "$base/NodeDa-Server.pyz.sig" -o NodeDa-Server.pyz.sig
```

After both downloads finish, [verify and install](#verify-and-install) in the same SSH session.

## Option 2 — Download and install directly

Download the [installer](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.8.12.20261228.134849/NodeDa-Server.pyz) and its [signature](https://github.com/NodeDaLLC/NodeDa-Server/releases/download/public-v1.8.12.20261228.134849/NodeDa-Server.pyz.sig). Keep both filenames unchanged. If you download on another computer, transfer both files to the Ubuntu server using a USB drive or a file transfer tool.

Open a terminal **on the Ubuntu server** in the folder containing both files. For example, if you saved them in Downloads, run `cd ~/Downloads`. SSH is optional for this method.

## Verify and install

Run this block from the folder containing both files. The public key verifies the installer before Ubuntu runs it with administrator privileges.

```sh
if ! command -v openssl >/dev/null; then
  sudo apt-get update && sudo apt-get install -y openssl
fi
cat > nodeda-release.pem <<'KEY'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAs8i2Y03Xj522Zu0DywyTgEvaHnc1wDWjRWOB8QHz03I=
-----END PUBLIC KEY-----
KEY
openssl pkeyutl -verify -rawin -pubin -inkey nodeda-release.pem \
  -in NodeDa-Server.pyz -sigfile NodeDa-Server.pyz.sig &&
sudo sh ./NodeDa-Server.pyz
```

If verification fails, stop and download both files again from the same release. Do not bypass the signature check.

1. Confirm the server's LAN address. If multiple addresses appear, choose the one your other devices can reach.
2. Press Enter to skip any optional integrations you don't use. The HTTPS desktop gateway and telemetry fields connect to existing services. WireGuard setup requires an unused `wg0` interface and a reachable endpoint on UDP port 51820.
3. Review the prompt and type `y` to install. Wait until the installer prints the portal URL and SHA-256 certificate fingerprint.
4. Open the printed address, such as `https://server-ip:8443`, from the same LAN. The server generates a local certificate. Compare the browser's certificate fingerprint with the installer output before trusting it. If they differ, stop.
5. Sign in with your Ubuntu username and password. If that password changes later, NodeDa and network folders follow at once. On Ubuntu 24.04, sign in to NodeDa once after changing it outside NodeDa to reopen network folders. **Settings → Users & Groups → Password sync** shows each account, and **Sync Now** updates your own network folder password. Open **Settings → About NodeDa Server** to confirm the installed build. Configure drives and shares under **Settings → Storage**.

## Hostnames and dynamic DNS

Open **Settings → Hostnames & DNS** as an administrator. You can rename Ubuntu and add multiple custom DNS names. Keep the LAN IP available when renaming. Each change requires your Ubuntu password.

1. Choose **Add domain** and enter the full name you control. Select **Cloudflare**, **DuckDNS** or **Other DNS provider**.
2. For Cloudflare, enter the zone and a separate API token for that connection. Limit its permissions to Zone Read and DNS Edit for the selected zone. You can also use a Global API key with the account email. Credentials stay in root-only storage on your server. Only use a trusted connection for setup.
3. Add the exact TXT record shown by the portal. Cloudflare users can choose **Create TXT in Cloudflare**. Other providers can publish the record from their DNS dashboard.
4. Choose **Check DNS** after the record propagates. Keep the TXT record in place. Only verified custom names can access the portal. NodeDa rechecks public DNS every 15 minutes. A missing proof disables the name. During lookup failures a previous verification expires within 24 hours.
5. Optional dynamic DNS uses ipify to check the public IPv4 address and updates a DNS-only A record through Cloudflare or DuckDNS. Updating an existing Cloudflare record requires explicit opt-in. For other providers, configure A, AAAA or CNAME records in their dashboard.

Existing installations with a supported Cloudflare DDNS timer retain that timer and token. NodeDa verifies the existing name against its authenticated zone and public A record. Additional names require TXT verification. The installed credential is available only for its existing zone.

DNS records are public. Keep private server addresses in local DNS and use a VPN for remote access. Adding a domain does not open ports or create a tunnel. If the local certificate changes, compare its fingerprint using a trusted connection. Removing a domain deletes the local connection and credential. Remove any unwanted provider records separately.

## About and licensing

Settings opens **About NodeDa Server**. Choose **Software** to search installed component versions, including Python and WireGuard tools. Choose **Licensing** to read available third-party notices. Some packages supply only a license identifier.

## WireGuard

Administrators can open **VPN → WireGuard** to create or edit numbered interfaces such as `wg0`, adjust tunnel addresses, ports, DNS, routing and startup, and manage peers. Changes require the administrator's Ubuntu password. Use a local connection and keep a second way to reach the server. Applying settings can interrupt tunnels. Choose **Keep settings** within 150 seconds or NodeDa will attempt to restore the previous configuration.

The editor manages server settings. Update affected device profiles, firewall rules and port forwarding separately. Existing server-side startup and shutdown scripts are preserved and can only be edited directly on the server. Set up the optional WireGuard endpoint during installation if you want automatic enrollment profiles.

## Personal accessibility settings

Open **Settings → Accessibility** to choose an appearance, adjust text size up to 200%, increase contrast, reduce motion, highlight keyboard focus or use larger controls. Speak Selection needs an on-device voice in your browser. Changes are saved to your Ubuntu account on this server and follow you across browsers.

## Software updates

**Upgrading from public 1.5 or 1.5.1** — If the portal offers an older release or reports that you are current, back up your server and run the latest public installer once using either download method and the [verification steps](#verify-and-install) above. Run it on the existing Ubuntu installation. Version 1.5.2 checks release numbers even when results arrive out of order. Servers enrolled for encrypted updates should continue using their own Software Updates page.

Open **Settings → Software Updates** to check for updates or turn automatic NodeDa Server updates off. They start enabled and run at **3:30 AM server time**. Updates verify the publisher's signature before installation. The portal may briefly restart.

Ubuntu package updates are separate. Changing Ubuntu releases is handled through Ubuntu. If the system Python version changes, rerun the verified installer to select the matching runtime.

## Nextcloud setup

New installations start with **Files**. The first administrator can keep Files or set up Nextcloud from the dashboard. Existing 1.5 installations retain their Nextcloud configuration. The launcher shows one file app at a time.

1. Open **Settings → Nextcloud** and select **Enable Nextcloud**. Choose a free local HTTPS port (9443 by default). Keep this port closed to the Internet.
2. Select the shares you want to link and confirm with your Ubuntu administrator password. You can leave all shares unlinked. In **Settings → Storage → Shares**, choose **Access** on a share to block users or grant read-only or read and write access. The same permissions apply in Files, SMB and linked Nextcloud folders. New accounts start blocked. In **Settings → Users**, select a standard user and choose **App access**. Both new and existing standard users start with no apps. Previously anonymous utilities now require sign-in. Grant Files and Nextcloud separately from SMB permissions. Server-wide Nextcloud features apply to everyone with Nextcloud access. Ubuntu administrators can turn supported installed features on or off for everyone in **Settings → Nextcloud**. Each change requires the administrator’s Ubuntu password.
3. Follow setup progress in Settings. NodeDa uses Podman to download the official Nextcloud 33 image and add SMB tools. Allow outbound access to Docker Hub and Debian package mirrors. If installation fails, resolve the issue shown and select **Retry setup**.
4. Open **Nextcloud** from the launcher and compare the certificate fingerprint with the trusted portal before signing in. Use your Ubuntu account and manage users in **Settings → Users & Groups**. Sign out of both sessions on shared devices.

Use **Configure** to change the HTTPS port or linked folders. Turning Nextcloud off stops its services and returns everyone to Files. Nextcloud data and share selections stay on the server. Independent Nextcloud installations remain separate.

Only selected shares use the pool. Nextcloud reads and writes the originals using encrypted SMB 3.1.1 with the signed-in user's permissions. Unlinking removes the connection and keeps the files. Deleting a file affects the original. Session credentials require an interactive login, so unattended access to these shares is limited. Nextcloud's own files, configuration and SQLite database live under `/var/lib/nodeda-cloud` on the system disk. Back up this directory consistently as well as your pools before upgrades.

## Existing servers

- **Existing Samba configuration** — Setup stops if it finds `/etc/samba/smb.conf` on a first installation. Back up the configuration and shares. If you want NodeDa to manage Samba, repeat the verification block with `--accept-samba` appended to the final command. Setup adds an include and can change global Samba behavior.
- **Already running NodeDa** — Use the portal's Software Updates page. Installations on the original enrolled channel should stay on that channel.
- **Change the LAN address or integrations** — Run `sudo /usr/bin/python3 -IB /opt/nodeda-public/current/NodeDa-Server.pyz --configure`. A changed address generates a new certificate. Run this again during the last 30 days of the certificate's one-year lifetime to renew it.
- **Portal won't open** — Check the address, LAN firewall and `sudo systemctl status nodeda-react`. For startup errors, run `sudo journalctl -u nodeda-react -n 50 --no-pager`. Remove personal information before sharing logs.

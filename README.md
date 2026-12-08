# Ironhold

Ironhold is a self-hosted game server manager: one static Linux binary that
runs, watches and maintains your game servers on your own hardware, with a
web panel in the browser.

- **Games:** Minecraft Java (vanilla, Paper, Folia, Purpur, Fabric, Forge,
  NeoForge, modpacks from Modrinth, CurseForge and FTB, Velocity), Minecraft
  Bedrock, Hytale, and SteamCMD games (Valheim, Project Zomboid and more).
- **Everyday work:** live console, file manager with uploads, players
  (whitelist, bans, moderation, offline inventories), backups with
  restore, retention and remote targets, schedules, updates with
  rehearsals and automatic policies.
- **Monitoring:** metrics and history, alerts, notifications (webhooks,
  Discord, web push), Prometheus and OpenTelemetry export.
- **Performance:** optimisations that can each be turned on and off, a lag
  doctor, hibernation of idle servers, restarts that keep players connected.
- **Panel:** users and permissions, passkeys, branding, a public status
  page, tunnels and DNS records, an MCP server, and SDKs for Rust,
  TypeScript and Python.

Every failure carries a stable `IH-*` code with its cause and fix.
Ironhold is free software under the GPL-3.0-only licence.

This repository holds the releases: each one has the binary, `SHA256SUMS`
and its signature, a signed `release.json` for self-update, the install
script, a `Dockerfile`, the SBOM (`ironhold.cdx.json`) and a `NOTICE`.

## Choosing how to install

| Your system | Recommended | Updates |
| --- | --- | --- |
| Debian, Ubuntu and derivatives | [apt repository](#debian-and-ubuntu-apt) | `sudo apt update && sudo apt upgrade` |
| Arch Linux and derivatives | [AUR package](#arch-linux-aur) `ironhold-bin` | `yay -Syu` (or your AUR helper) |
| Fedora, openSUSE, any other systemd distribution | [install script](#any-distribution-the-install-script) | from the panel, or the script again |
| Docker | [Docker image](#docker) | rebuild the image |

The apt repository and the AUR package are published from release 0.9.6 on.
Use one method per machine: to switch, see
[Switching method](#switching-method).

## Requirements

- Linux on x86_64 with systemd.
- Root access (sudo) for the install.
- About 100 MB for Ironhold itself, plus the space of your game servers and
  backups in `/var/lib/ironhold`.

Every method installs the system packages Ironhold needs: CA certificates
and the 32-bit C libraries SteamCMD needs. Java runtimes, SteamCMD and the
game servers themselves are downloaded by Ironhold when a server needs them.

## Install

### Debian and Ubuntu (apt)

Add the repository and its signing key once:

```sh
curl -fsSL https://zabovv.github.io/IronHold-Hosting/ironhold.gpg | sudo tee /usr/share/keyrings/ironhold.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/ironhold.gpg] https://zabovv.github.io/IronHold-Hosting stable main" | sudo tee /etc/apt/sources.list.d/ironhold.list
```

then install:

```sh
sudo apt update
sudo apt install ironhold
```

apt installs the dependencies, creates the `ironhold` user, the data folder
`/var/lib/ironhold` and the configuration `/etc/ironhold/ironhold.toml`, then
enables and starts the service. The repository is signed: apt refuses any
package that does not match the key. One package serves every Debian and
Ubuntu release (the binary is static).

### Arch Linux (AUR)

SteamCMD's 32-bit libraries come from the `multilib` repository: enable it in
`/etc/pacman.conf` (uncomment the `[multilib]` section and its `Include`
line, then `sudo pacman -Syu`). Then, with an AUR helper:

```sh
yay -S ironhold-bin
sudo systemctl enable --now ironhold
```

The package checks the release binary's SHA-256, installs the same layout as
the Debian package and, as usual on Arch, does not start the service by
itself.

### Any distribution: the install script

```sh
curl -fsSL https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download/install.sh | sudo sh -s -- --start
```

The script:

1. checks the machine (Linux x86_64) and that it runs as root;
2. installs the system packages with the distribution's package manager
   (apt-get, dnf, pacman or zypper); on Arch it enables `multilib` and runs
   `pacman -Syu`, so the system is upgraded too;
3. downloads the binary and checks its SHA-256 before writing anything;
4. installs the binary in `/opt/ironhold/bin/ironhold` (linked from
   `/usr/local/bin/ironhold`), the configuration (only when absent), the data
   folder, the system user `ironhold` and the systemd unit;
5. with `--start`, enables and starts the service.

When a step fails it prints an `IH-PKG-*` code with the fix, and nothing is
installed.

| Option | Meaning |
| --- | --- |
| `--start` | enable and start the service once installed |
| `--version V` | install release `V` instead of the latest |
| `--public-key FILE` | also check the release signature ([below](#checking-a-release-signature)) |
| `--no-deps` | do not install the system packages |
| `--prefix DIR` | where the binary goes (default `/opt/ironhold`) |
| `--root DIR` | install every path under `DIR`, for packagers |
| `--help` | the options |

Options go after `sh -s --` when the script is piped, as above.

### Docker

The image is built from a release's `Dockerfile` and binary:

```sh
mkdir ironhold-image && cd ironhold-image
base=https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download
curl -fsSLO "$base/Dockerfile" -O "$base/ironhold-x86_64-unknown-linux-musl" -O "$base/SHA256SUMS"
grep ironhold-x86_64-unknown-linux-musl SHA256SUMS | sha256sum -c -
docker build -t ironhold .
docker run -d --name ironhold --restart unless-stopped \
  -v ironhold:/var/lib/ironhold -p 8443:8443 -p 25565:25565 ironhold
```

Publish each game server's port as well (`-p` once per port).

## First start

1. Open the panel: `https://<your-server>:8443`. The certificate is
   self-signed at first, so the browser asks you to accept it (a certificate
   of your own: `api.tls = "files"` in the configuration).
2. Enter the one-time setup code and create the first administrator:

   ```sh
   sudo cat /var/lib/ironhold/state/setup-code
   # Docker: docker exec ironhold cat /var/lib/ironhold/state/setup-code
   ```

3. Create or import your first game server from the panel.

On a remote machine, open port 8443 and the game ports (25565 for Minecraft
Java, for example) in the firewall, such as `sudo ufw allow 8443/tcp`.

## Where things are

| Path | What |
| --- | --- |
| `/etc/ironhold/ironhold.toml` | the configuration (kept by every update) |
| `/var/lib/ironhold/state` | the daemon's state: database, keys, setup code, TLS certificate |
| `/var/lib/ironhold/data` | game servers, backups, Java runtimes, panel settings |
| `/usr/bin/ironhold` | the binary (apt, AUR) |
| `/opt/ironhold/bin/ironhold` | the binary (install script), linked from `/usr/local/bin/ironhold` |
| `ironhold.service` | the systemd service, running as the user `ironhold` |

Most settings can be changed from the panel (Settings); the configuration
file holds the rest. A change applies at the next start:
`sudo systemctl restart ironhold`.

## Update

Updates keep the configuration, the data and the game servers. Restarting
Ironhold's service does not stop the game servers: they keep running and the
new version takes them over.

### apt

```sh
sudo apt update && sudo apt upgrade
```

The package restarts the service. Unattended upgrades work too, since the
repository is an ordinary apt source.

### AUR

```sh
yay -Syu
```

The package restarts a running service.

In an apt or AUR install the panel's self-update is off: the **Panel
updates** card in Settings shows the command above instead, so the package
manager always knows the installed version.

### Install script: from the panel (recommended)

Settings, card **Panel updates**. Ironhold checks for a newer release every
24 hours (or when you click Check), downloads it, verifies its signature with
the release key built into it, and hands the running game servers over to
the new version without stopping them. If the new version does not start or
does not confirm in time, the previous one is put back automatically and the
card shows why (`IH-SUP-*`). The check interval is the setting
`self_update.check_interval_h` (0 checks only when asked).

### Install script: by hand

Run the install command again: it replaces the binary and keeps the
configuration and the data. Then restart the service:

```sh
curl -fsSL https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download/install.sh | sudo sh
sudo systemctl restart ironhold
```

### Docker

Build the image again from the new release's files (the commands of the
install section, in a new folder), then recreate the container with the same
volume:

```sh
docker stop ironhold && docker rm ironhold
docker run -d --name ironhold --restart unless-stopped \
  -v ironhold:/var/lib/ironhold -p 8443:8443 -p 25565:25565 ironhold
```

Self-update does not apply in a container (the image is read-only), and
stopping the container stops its game servers: update when players can
take a short break.

### Which version is running

`ironhold --version`, or the Panel updates card. With apt:
`apt-cache policy ironhold` also shows the newest available.

### Going back to an earlier version

- **apt:** the repository keeps the three newest versions:
  `sudo apt install ironhold=<version>` (for example `0.9.6`).
- **Install script:** `... | sudo sh -s -- --version <version>`, then
  `sudo systemctl restart ironhold`.
- **AUR:** reinstall an older package from your helper's cache
  (`/var/cache/pacman/pkg` or the helper's own folder) with `pacman -U`.

The GitHub releases page keeps the three newest releases too.

## Switching method

To move from the install script to apt or the AUR, remove the script's
binary and unit first (the data and the configuration stay and are used by
the package):

```sh
sudo systemctl disable --now ironhold
sudo rm -f /usr/local/bin/ironhold /etc/systemd/system/ironhold.service
sudo rm -rf /opt/ironhold
sudo systemctl daemon-reload
```

then install with apt or the AUR as above. A unit left in
`/etc/systemd/system` would take precedence over the package's.

## Troubleshooting

```sh
systemctl status ironhold                 # is it running?
journalctl -u ironhold -e                 # the daemon's log
sudo -u ironhold ironhold --config /etc/ironhold/ironhold.toml doctor
```

`doctor` checks the installation and prints what to fix. Every error, in the
panel, the log or the install script, carries an `IH-*` code followed by its
cause and fix.

## Checking a release signature

Each release's `SHA256SUMS` is signed with the Ed25519 release key (the apt
repository has its own key, which apt verifies by itself). Save the
release public key as `ironhold-release.pem`:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAEpmW9/urSb8nWFcQ83zFak/OTEKmP0+zI03ZQ4lJu28=
-----END PUBLIC KEY-----
```

and give it to the install script (it needs `openssl`); nothing is installed
when the signature does not verify:

```sh
curl -fsSLO https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download/install.sh
sudo sh install.sh --public-key ironhold-release.pem --start
```

## Uninstall

- **apt:** `sudo apt remove ironhold`
- **AUR:** `yay -R ironhold-bin`
- **Install script:** the four commands of [Switching method](#switching-method).
- **Docker:** `docker rm -f ironhold` (the volume `ironhold` keeps the data).

Uninstalling stops the service but leaves the game servers running and
keeps `/etc/ironhold` and `/var/lib/ironhold` (data, backups, game
servers). To stop the servers first:
`sudo -u ironhold ironhold --config /etc/ironhold/ironhold.toml ctl stop-all`. Remove the
folders and the user (`sudo userdel ironhold`) only when you no longer need
them.

## Licence

GPL-3.0-only. Third-party notices are in each release's `NOTICE`.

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

## Requirements

- Linux on x86_64 with systemd (Ubuntu, Debian, Fedora, Arch, openSUSE and
  others).
- Root access for the install.

The install script installs the system packages Ironhold needs. Java,
SteamCMD and the game servers are downloaded by Ironhold itself when a
server needs them.

## Install

```sh
curl -fsSL https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download/install.sh | sudo sh -s -- --start
```

The script:

1. checks the machine (Linux x86_64) and that it runs as root;
2. installs the system packages with the distribution's package manager:
   CA certificates, curl and the 32-bit C libraries SteamCMD needs
   (on Arch it enables the `multilib` repository and runs `pacman -Syu`,
   so the system is upgraded too);
3. downloads the binary and checks its SHA-256 before writing anything;
4. installs the binary in `/opt/ironhold/bin/ironhold` (linked from
   `/usr/local/bin/ironhold`), the configuration in
   `/etc/ironhold/ironhold.toml` (only when absent), the data in
   `/var/lib/ironhold`, the system user `ironhold` and the systemd unit
   `ironhold.service`;
5. with `--start`, enables and starts the service.

Then open the panel on port 8443 (`https://<your-server>:8443`; the
certificate is self-signed at first, so the browser asks you to accept
it) and enter the one-time setup code:

```sh
sudo cat /var/lib/ironhold/state/setup-code
```

On a remote machine, open port 8443 and the game ports (25565 for
Minecraft Java, for example) in the firewall.

### Options

| Option | Meaning |
| --- | --- |
| `--start` | enable and start the service once installed |
| `--version V` | install release `V` instead of the latest |
| `--public-key FILE` | also check the release signature (below) |
| `--no-deps` | do not install the system packages |
| `--prefix DIR` | where the binary goes (default `/opt/ironhold`) |
| `--root DIR` | install every path under `DIR`, for packagers |
| `--help` | the options |

Options go after `sh -s --` when the script is piped, as in the command
above.

### Checking the signature

Each release's `SHA256SUMS` is signed with the Ed25519 release key. Save the
public key as `ironhold-release.pem`:

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAEpmW9/urSb8nWFcQ83zFak/OTEKmP0+zI03ZQ4lJu28=
-----END PUBLIC KEY-----
```

and pass it to the script (it needs `openssl`); nothing is installed when
the signature does not verify:

```sh
curl -fsSLO https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download/install.sh
sudo sh install.sh --public-key ironhold-release.pem --start
```

### Docker

The image is built from a release's `Dockerfile` and binary:

```sh
mkdir ironhold-image && cd ironhold-image
base=https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download
curl -fsSLO "$base/Dockerfile" -O "$base/ironhold-x86_64-unknown-linux-musl" -O "$base/SHA256SUMS"
grep ironhold-x86_64-unknown-linux-musl SHA256SUMS | sha256sum -c -
docker build -t ironhold .
docker run -d --name ironhold -v ironhold:/var/lib/ironhold -p 8443:8443 -p 25565:25565 ironhold
```

Publish each game server's port as well. The setup code is in the volume:
`docker exec ironhold cat /var/lib/ironhold/state/setup-code`.

## Update

**From the panel (recommended).** Settings, card **Panel updates**: Ironhold
checks for a newer signed release every 24 hours (or when you ask),
downloads it, verifies its signature and hands the running game servers over
to the new version without stopping them. If the new version does not start
or does not confirm in time, the previous one is put back automatically.

**With the install script.** Run the install command again: it installs the
new binary and keeps the configuration and the data. Then restart the
service:

```sh
curl -fsSL https://github.com/ZaBovv/IronHold-Hosting/releases/latest/download/install.sh | sudo sh
sudo systemctl restart ironhold
```

Stopping or restarting the service leaves the game servers running;
`ironhold ctl stop-all` stops them.

**Docker.** Rebuild the image from the new release's `Dockerfile` and
recreate the container with the same volume.

## Uninstall

```sh
sudo systemctl disable --now ironhold
sudo rm -rf /opt/ironhold /usr/local/bin/ironhold /etc/systemd/system/ironhold.service
sudo systemctl daemon-reload
```

`/etc/ironhold` (configuration) and `/var/lib/ironhold` (data, backups and
game servers) are left in place: remove them too, and the `ironhold` user
(`sudo userdel ironhold`), only when you no longer need them.

## Licence

GPL-3.0-only. Third-party notices are in each release's `NOTICE`.

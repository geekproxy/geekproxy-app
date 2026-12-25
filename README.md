# GeekProxy app: system-wide proxy client for macOS, Windows and Linux

GeekProxy sends all traffic of a computer or a server through a proxy. You add your proxies, pick a profile and turn the tunnel on. Every program goes through the proxy, not only the browser.

There are two builds:

- **GeekProxy**, a desktop app with a window for macOS, Windows and Linux.
- **geekproxyd**, a command-line proxy client for servers. It has no window, runs as a system service on Debian, macOS and Windows, and is driven from the terminal.

Supported proxy types: SOCKS5, HTTP, HTTPS, Shadowsocks and Hysteria2.

![GeekProxy main window with a profile selected and the tunnel on](docs/app-main-on.png)

## Contents

- [Features](#features)
- [Download](#download)
- [Install the desktop app](#install-the-desktop-app)
- [geekproxyd: proxy client for servers without a window](#geekproxyd-proxy-client-for-servers-without-a-window)
  - [Install on Debian](#install-on-debian)
  - [Install on macOS](#install-on-macos)
  - [Install on Windows](#install-on-windows)
  - [Commands](#commands)
  - [Profile flags: rotation and proxy checks](#profile-flags-rotation-and-proxy-checks)
  - [Proxy flags: type, address, username and password](#proxy-flags-type-address-username-and-password)
  - [Profiles as JSON files](#profiles-as-json-files)
  - [TorGhost](#torghost)
  - [Local control interface](#local-control-interface)
- [Checksums](#checksums)
- [Proxies and support](#proxies-and-support)

## Features

| Feature | What it means |
|---|---|
| All traffic through a proxy | Every program on the machine goes through the proxy. Nothing has to be set up one by one |
| Profiles | A profile is a set of one or several proxies. Each profile shows its latency in milliseconds |
| Rotation | Proxies inside a profile change on a timer or when the current one stops responding, in order or at random |
| Proxy check | Shows the external IP, the latency and whether UDP works |
| Proxy types | SOCKS5, HTTP, HTTPS, Shadowsocks, Hysteria2 |
| TorGhost | A built-in profile that sends traffic through the Tor network |
| Server build | The same engine as a system service with a command-line interface |

## Download

Current version: 0.2.0. The links always point to the latest release.

| System | File |
|---|---|
| macOS, Apple Silicon and Intel | [GeekProxy-macos-universal.dmg](https://github.com/geekproxy/geekproxy-app/releases/latest/download/GeekProxy-macos-universal.dmg) |
| Windows x64 | [GeekProxy-Setup-windows-amd64.exe](https://github.com/geekproxy/geekproxy-app/releases/latest/download/GeekProxy-Setup-windows-amd64.exe) |
| Windows ARM64 | [GeekProxy-Setup-windows-arm64.exe](https://github.com/geekproxy/geekproxy-app/releases/latest/download/GeekProxy-Setup-windows-arm64.exe) |
| Linux x86_64, package | [geekproxy-linux-amd64.deb](https://github.com/geekproxy/geekproxy-app/releases/latest/download/geekproxy-linux-amd64.deb) |
| Linux ARM64, package | [geekproxy-linux-arm64.deb](https://github.com/geekproxy/geekproxy-app/releases/latest/download/geekproxy-linux-arm64.deb) |
| Linux x86_64, single file | [GeekProxy-linux-amd64](https://github.com/geekproxy/geekproxy-app/releases/latest/download/GeekProxy-linux-amd64) |
| Linux ARM64, single file | [GeekProxy-linux-arm64](https://github.com/geekproxy/geekproxy-app/releases/latest/download/GeekProxy-linux-arm64) |

Server build, geekproxyd:

| System | File |
|---|---|
| Debian, x86_64 and ARM64 | [geekproxyd-linux.tar.gz](https://github.com/geekproxy/geekproxy-app/releases/latest/download/geekproxyd-linux.tar.gz) |
| macOS, Apple Silicon and Intel | [geekproxyd-macos-universal.tar.gz](https://github.com/geekproxy/geekproxy-app/releases/latest/download/geekproxyd-macos-universal.tar.gz) |
| Windows x64 | [geekproxyd-windows-amd64.zip](https://github.com/geekproxy/geekproxy-app/releases/latest/download/geekproxyd-windows-amd64.zip) |

## Install the desktop app

### macOS

1. Open the downloaded `.dmg` file and drag the GeekProxy icon onto the Applications folder.
2. Start the app from the Applications folder only, not from the disk image window. Otherwise the background service remembers a temporary path and stops starting.
3. On the first start macOS blocks the app, because it is not distributed through the App Store. You allow it once with one command in Terminal, then open the app again:

```
xattr -dr com.apple.quarantine /Applications/GeekProxy.app
```

The way without Terminal: press Done in the block window, open System Settings, the Privacy & Security section, and press Open Anyway next to the message about GeekProxy. On macOS 14 and older it is enough to right-click the app in Applications and choose Open.

On the first start the app asks for the administrator password of your Mac. It is needed to install a background service: without it all traffic cannot be sent through a proxy.

### Windows

Run `GeekProxy-Setup-windows-amd64.exe` and go through the installer steps. Administrator rights are required: the app installs a system service. On Windows on ARM take `GeekProxy-Setup-windows-arm64.exe`.

### Linux

Install the package with one command. On ARM64 take the `linux-arm64` package.

```
sudo apt install ./geekproxy-linux-amd64.deb
```

### First setup

1. Press the gear in the top right corner, then New profile, and give the profile a name.
2. Press Add proxy. Choose the type, then enter the address with the port, the username and the password.
3. If the profile holds several proxies, turn on Switch proxy automatically and choose when to change the proxy: on a timer or when the current one stops responding.
4. Pick the profile in the list and press the round button. The status changes to Active and all traffic of the computer goes through the proxy.

## geekproxyd: proxy client for servers without a window

`geekproxyd` is a command-line proxy client for machines that have no screen: a VPS, a dedicated server, a home server, a build machine. It installs as a system service, starts with the system and keeps a tunnel that sends all traffic of the machine through a proxy.

What it does:

- routes all traffic of the machine through one proxy, with no per-program setup;
- works with SOCKS5, HTTP, HTTPS, Shadowsocks and Hysteria2 proxies, and with the Tor network;
- groups proxies into profiles and switches between them with one command;
- rotates proxies inside a profile on a timer or when the current proxy stops answering;
- tests proxies and shows their latency in milliseconds;
- runs as a systemd service on Debian, a launchd daemon on macOS and a Windows service;
- stores profiles as plain JSON files, so they can be rolled out by any configuration tool;
- has a local control interface on `127.0.0.1` for your own scripts.

> **Warning.** The tunnel takes over all traffic of the machine, only the proxy addresses themselves stay outside. On a server you reach over SSH or RDP your own session will most likely drop. There is no mode for selected programs only.

![geekproxyd in a terminal: the service starts and rotates the proxies of a profile](docs/app-terminal-service.png)

| System | What it needs | Runs as |
|---|---|---|
| Debian, x86_64 and ARM64 | Root, `/dev/net/tun`, `ip route` and `iptables` | systemd service `geekproxy` |
| macOS, Apple Silicon and Intel | Root | launchd daemon `io.geekproxy.core` |
| Windows x64 | Administrator rights | Windows service `GeekProxy` |

### Install on Debian

Download the archive and unpack it into the home folder of a regular user. The installer asks for the user name and takes the files from `/home/<user>/geekproxy`.

```
curl -LO https://github.com/geekproxy/geekproxy-app/releases/latest/download/geekproxyd-linux.tar.gz
tar -xzf geekproxyd-linux.tar.gz -C ~
sudo bash ~/geekproxy/install.sh
```

The installer picks the build for the machine's architecture and copies it to `/usr/local/bin/geekproxyd`. It creates the folder `/etc/geekproxy`, readable by root only, writes the systemd unit `geekproxy.service`, then enables and starts the service. If `tor` is missing, the installer puts it in through apt. It is needed only for the TorGhost profile.

Installing again replaces the program but keeps `/etc/geekproxy/config.json`, so your profiles stay.

Service and log:

```
sudo systemctl start geekproxy
sudo systemctl stop geekproxy
sudo systemctl restart geekproxy
sudo systemctl status geekproxy
sudo journalctl -u geekproxy -n 30 --no-pager
```

Removal:

```
sudo systemctl disable --now geekproxy
sudo rm /etc/systemd/system/geekproxy.service
sudo systemctl daemon-reload
sudo rm /usr/local/bin/geekproxyd
sudo rm -rf /etc/geekproxy
```

The last line also removes the settings and the profiles. Leave it out to keep them for the next install.

### Install on macOS

One file holds both architectures, Apple Silicon and Intel.

```
curl -LO https://github.com/geekproxy/geekproxy-app/releases/latest/download/geekproxyd-macos-universal.tar.gz
tar -xzf geekproxyd-macos-universal.tar.gz
sudo bash geekproxyd-macos/install.sh
```

The installer copies the program to `/usr/local/bin/geekproxyd` and creates the folder `/etc/geekproxy`, readable by root only. Then it writes the launchd daemon `/Library/LaunchDaemons/io.geekproxy.core.plist` and loads it. For the TorGhost profile install `tor` yourself: `brew install tor`.

Service and log. The first line stops the service, the second starts it, the third shows its state, the fourth restarts it.

```
sudo launchctl bootout system /Library/LaunchDaemons/io.geekproxy.core.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/io.geekproxy.core.plist
sudo launchctl print system/io.geekproxy.core
sudo launchctl kickstart -k system/io.geekproxy.core
sudo tail -f /var/log/geekproxy.log
```

Removal:

```
sudo launchctl bootout system /Library/LaunchDaemons/io.geekproxy.core.plist
sudo rm /Library/LaunchDaemons/io.geekproxy.core.plist
sudo rm /usr/local/bin/geekproxyd
sudo rm -rf /etc/geekproxy
```

### Install on Windows

Unpack `geekproxyd-windows-amd64.zip`, double-click `install.bat` and confirm the Administrator prompt. The same from an Administrator PowerShell:

```
powershell -ExecutionPolicy Bypass -File install.ps1
```

The installer puts the program in `C:\Program Files\GeekProxy` and creates `C:\ProgramData\GeekProxy` for the settings. It registers the `GeekProxy` service, which starts with the system, and adds the program folder to PATH. Open a new console window after the install, otherwise the `geekproxyd` command is not found.

Service and log:

```
sc start GeekProxy
sc stop GeekProxy
sc query GeekProxy
Get-Content C:\ProgramData\GeekProxy\geekproxyd.log -Wait -Tail 30
```

Removal:

```
sc stop GeekProxy
sc delete GeekProxy
rmdir /s /q "C:\Program Files\GeekProxy"
rmdir /s /q "C:\ProgramData\GeekProxy"
```

### Commands

An example: create a profile with rotation, add a proxy and bring the tunnel up.

```
sudo geekproxyd profile add germany --rotate on --rotate-interval 120
sudo geekproxyd proxy add germany --type socks5 --address IP:PORT --user LOGIN --pass PASSWORD
sudo geekproxyd start germany
```

| Command | What it does |
|---|---|
| `geekproxyd status` | What is running right now: the tunnel, the profile, the address and its latency |
| `geekproxyd list` | Every profile with its latency |
| `geekproxyd list <profile>` | The addresses inside one profile |
| `geekproxyd start <profile> [flags]` | Switch to the profile and bring the tunnel up |
| `geekproxyd stop` | Bring the tunnel down |
| `geekproxyd restart <profile> [flags]` | Bring the tunnel down and up again |
| `geekproxyd profile add <name> [flags]` | Create a profile |
| `geekproxyd profile set <name> [flags]` | Change a profile |
| `geekproxyd profile rm <name>` | Delete a profile |
| `geekproxyd proxy add <profile> [flags]` | Add a proxy to a profile |
| `geekproxyd proxy rm <profile> <address or id>` | Remove a proxy from a profile |

On Debian and macOS every command runs through `sudo`, on Windows in an Administrator console. The commands talk to the running service, and every change is written to the settings file at once.

Names are case-insensitive, and a profile can be named by its name or by its id. With no name, `start` and `restart` use the profile that is already selected. A name of several words needs quotes when flags follow it.

This is how `list` looks. The star marks the active profile. Latency is measured every 60 seconds.

```
  NAME                     LATENCY      PROXIES   ID
* germany                  84 ms        2 of 3    prof-mww0k33mo4  rotation on
  http world               no answer    1 of 1    prof-mww0kc8yf0
```

### Profile flags: rotation and proxy checks

The same flags work on `profile add`, `profile set`, `start` and `restart`. On `start` and `restart` they are applied first and the tunnel comes up after. A flag you leave out is left alone.

| Flag | Values |
|---|---|
| `--rotate` | `on` or `off`. Rotate proxies inside the profile |
| `--rotate-mode` | `interval`: on a timer. `on_error`: only when the current proxy stops answering |
| `--rotate-order` | `sequential` or `random` |
| `--rotate-interval` | Seconds between changes in `interval` mode |
| `--health-check` | Seconds between tests of the current proxy. `0` means never |
| `--check-before-switch` | `on` or `off`. Test a candidate before switching to it |

A new profile starts with rotation off, mode `interval`, order `sequential`, interval 300 seconds, no health check, and candidates tested before switching.

```
sudo geekproxyd profile add germany --rotate on --rotate-interval 120 --health-check 30
```

### Proxy flags: type, address, username and password

| Flag | What it sets |
|---|---|
| `--type` | `socks5` (default), `http`, `https`, `shadowsocks`, `hysteria2`, `tor` |
| `--address` | `host:port`. Required for every type but `tor` |
| `--user`, `--pass` | Username and password |
| `--method` | Cipher. Required for `shadowsocks`, for example `aes-256-gcm` |
| `--sni` | Server name in the certificate. `hysteria2` only |
| `--insecure` | Skip certificate checking. `hysteria2` only |
| `--up`, `--down` | Channel speed in Mbit/s. `hysteria2` only, `0` means auto |
| `--off` | Add the proxy disabled |

```
sudo geekproxyd proxy add germany --type socks5 --address IP:PORT --user LOGIN --pass PASSWORD
sudo geekproxyd proxy add germany --type shadowsocks --address IP:PORT --method aes-256-gcm --pass PASSWORD
sudo geekproxyd proxy rm germany IP:PORT
```

A proxy is removed by its `host:port` or by the id that `list <profile>` prints.

### Profiles as JSON files

A profile can be a separate JSON file. On Debian and macOS the folder is `/etc/geekproxy/profiles/`, on Windows `C:\ProgramData\GeekProxy\profiles\`. The file name becomes the profile name: `germany.json` gives the profile `germany`.

```
sudo install -d -m 700 /etc/geekproxy/profiles
sudo nano /etc/geekproxy/profiles/germany.json
sudo chmod 600 /etc/geekproxy/profiles/germany.json
```

Minimal content:

```json
{
  "proxies": [
    { "type": "socks5", "address": "IP:PORT", "username": "LOGIN", "password": "PASSWORD" }
  ]
}
```

The folder is re-read every 5 seconds, so a new file needs no restart. Deleting a file does not delete the profile: a file removed by accident does not take working settings with it. To delete a profile, use `geekproxyd profile rm`.

The files hold passwords. Keep them readable by root only, on Windows by administrators only.

Proxy fields:

| Field | Applies to | Meaning |
|---|---|---|
| `type` | all | `socks5`, `http`, `https`, `shadowsocks`, `hysteria2`, `tor` |
| `address` | all but `tor` | `host:port` |
| `username`, `password` | all | Username and password |
| `enabled` | all | Whether the proxy takes part in the work. Missing means yes |
| `method` | shadowsocks | Cipher, for example `aes-256-gcm` |
| `sni` | hysteria2 | Server name in the certificate. Empty takes it from the address |
| `insecure` | hysteria2 | Skip certificate checking, for self-signed certificates |
| `up_mbps`, `down_mbps` | hysteria2 | Channel speed. `0` means auto, the recommended value |

Rotation changes proxies inside one profile. Between profiles you switch yourself.

```json
{
  "proxies": [ "..." ],
  "rotation": {
    "enabled": true,
    "mode": "interval",
    "order": "sequential",
    "interval_seconds": 300,
    "health_check_seconds": 60,
    "check_before_switch": true
  }
}
```

| Field | Meaning |
|---|---|
| `mode` | `interval`: change on a timer. `on_error`: only when the current proxy stops answering |
| `order` | `sequential` or `random` |
| `interval_seconds` | How often to change in `interval` mode |
| `health_check_seconds` | How often to test the current proxy. `0` means never |
| `check_before_switch` | Test the candidate first, so the service does not move onto a dead proxy |

### TorGhost

TorGhost is a built-in profile that sends traffic through the Tor network. It is not stored in the profile list, and it has one setting: how often to change the Tor identity.

After a fresh install it is hidden. In the desktop app open the profile list and press show next to it. On a server open the settings file, set `"tor_hidden": false` and restart the service:

```
sudo nano /etc/geekproxy/config.json
sudo systemctl restart geekproxy
sudo geekproxyd start torghost
```

On Windows the file is `C:\ProgramData\GeekProxy\config.json`. Entering the Tor network takes up to half a minute. The profile needs `tor` installed on the machine.

### Local control interface

The service listens on `127.0.0.1:47821`, on the machine itself only. The access key lies in the `token` file next to the settings and is passed in the `X-GeekProxy-Token` header.

```
T=$(sudo cat /etc/geekproxy/token)
sudo curl -s -H "X-GeekProxy-Token: $T" http://127.0.0.1:47821/v1/state
```

| Address | Request body | What it does |
|---|---|---|
| `/v1/state` | empty | Status, profile list, latencies |
| `/v1/profiles/save` | a whole profile | Create a profile or replace one by id |
| `/v1/profiles/delete` | `{"id":"..."}` | Delete a profile |
| `/v1/profiles/activate` | `{"id":"..."}` | Make a profile current |
| `/v1/proxies/activate` | `{"id":"..."}` | Switch to a proxy inside the current profile |
| `/v1/profiles/check` | `{"profile_id":"...","proxy_id":"..."}` | Test one proxy |
| `/v1/tunnel/start` | empty | Bring the tunnel up |
| `/v1/tunnel/stop` | empty | Bring the tunnel down |
| `/v1/tor/hidden` | `{"hidden":false}` | Hide the built-in TorGhost or bring it back |

Every address except `/v1/profiles/check` answers with the full state. Latencies are in milliseconds, `-1` means the proxy did not answer.

## Checksums

Every release has a `SHA256SUMS.txt` file. Compare it with the file you downloaded:

```
shasum -a 256 GeekProxy-macos-universal.dmg
```

## Proxies and support

Proxies, prices and the dashboard are at [geekproxy.io](https://geekproxy.io).

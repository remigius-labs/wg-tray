# wg-tray

A lightweight WireGuard VPN system tray icon for Linux. Click to connect, disconnect, or switch servers — no terminal needed.

Works on any desktop that supports `AppIndicator3` (GNOME, KDE, Hyprland + Waybar, Sway, etc.).

## Screenshots

![Menu](screenshots/menu.png)
![VPN Connected](screenshots/connected.png)
![Connection lost](screenshots/connectionlost.png)

## Features

- **One-click connect/disconnect** from the system tray menu
- **Auto-reconnect** to last-used server on startup and after suspend/resume
- **Live status monitoring** — polls `wg show` every 3 seconds
- **Desktop notifications** on connect, disconnect, and connection loss
- **Smart status detection** — connected, stale handshake, no network, disconnected
- **Hot-reload** — drop a new `.conf` in `configs/` and it appears in the menu
- **Clean server labels** — `wg-us-ny-453.conf` displays as `US NY`
- **Fastest server** — ping all endpoints, connect to the lowest latency

## Prerequisites

- Python 3.8+
- WireGuard (`wg`, `wg-quick`)
- GTK 3 and AppIndicator3
- `libnotify` (`notify-send`)
- Passwordless `sudo` for `wg`, `wg-quick`, and `ip`

### Install dependencies

**Arch Linux:**

```bash
sudo pacman -S wireguard-tools python-gobject libappindicator-gtk3 libnotify
```

**Debian / Ubuntu:**

```bash
sudo apt install wireguard-tools gir1.2-appindicator3-0.1 python3-gi libnotify-bin
```

**Fedora:**

```bash
sudo dnf install wireguard-tools libappindicator-gtk3 python3-gobject libnotify
```

### Passwordless sudo

wg-tray needs to run `wg`, `wg-quick`, and `ip` as root. Add to `/etc/sudoers.d/wg-tray`:

```
%wheel ALL=(ALL) NOPASSWD: /usr/bin/wg, /usr/bin/wg-quick, /usr/sbin/ip
```

## Setup

```bash
git clone https://github.com/remigius-labs/wg-tray.git
cd wg-tray
chmod +x wg-tray.py
```

Copy your WireGuard `.conf` files into the `configs/` directory:

```bash
cp /path/to/wg-nl-93.conf configs/
```

Config filenames determine the menu labels — `wg-nl-93.conf` shows as **NL**, `wg-us-ny-453.conf` shows as **US NY**.

## Usage

```bash
./wg-tray.py
```

The tray icon appears with a menu listing all servers from `configs/`. Click a server to connect. The icon changes to indicate connection status:

| Icon | Meaning |
|------|---------|
| 🔒 `security-high-symbolic` | Connected — tunnel active, recent handshake |
| 🔓 `security-low-symbolic` | Disconnected, stale, or no network |

### Tray menu

- **Disconnect** — tears down all active WireGuard interfaces
- **Server list** — click to connect; active server shows ✓ (or ⚠ if stale)
- **Open configs folder** — opens the `configs/` directory in your file manager

## Autostart

### Waybar (Hyprland / Sway)

Add to your Waybar config (`~/.config/waybar/config`):

```jsonc
"custom/vpn": {
    "exec": "/path/to/wg-tray/wg-tray.py",
    "restart-interval": 0
}
```

Or simply add `wg-tray.py` to your compositor's autostart. For Hyprland (`~/.config/hypr/hyprland.conf`):

```
exec-once = /path/to/wg-tray/wg-tray.py
```

### systemd (any desktop)

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/wg-tray.service << 'EOF'
[Unit]
Description=WireGuard VPN tray icon
After=graphical-session.target

[Service]
ExecStart=/path/to/wg-tray/wg-tray.py
Restart=on-failure

[Install]
WantedBy=graphical-session.target
EOF

systemctl --user enable --now wg-tray.service
```

## How it works

1. On startup, reads all `.conf` files from `configs/` and builds a GTK menu
2. Reconnects to the last-used server (stored in `prefs.json`)
3. Every 3 seconds, runs `sudo wg show` to check tunnel status
4. Classifies the connection as one of four states:
   - **connected** — interface up, handshake within 3 minutes
   - **stale** — interface up, but handshake older than 3 minutes
   - **no-network** — interface up, but can't reach the endpoint
   - **disconnected** — no WireGuard interface running
5. Updates the tray icon and sends desktop notifications on state changes

## License

[MIT](LICENSE)

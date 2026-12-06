
## Problem
The Logitech K780 keyboard (connected via Bluetooth) maps F10, F11, and F12 to media functions (mute, volume down, volume up) by default. The goal is to remap them to standard F10, F11, F12 keys without affecting the ThinkPad's built-in keyboard.

Solaar does not work for Bluetooth-connected Logitech devices — it only supports USB receivers (Unifying/Bolt).

## Solution: keyd

`keyd` is a key remapping daemon that works at the kernel/evdev level. It is not available in Ubuntu's apt repositories and must be built from source.

## Installation

```bash
sudo apt install git build-essential
git clone https://github.com/rvaiya/keyd /tmp/keyd
cd /tmp/keyd && make && sudo make install
sudo systemctl enable --now keyd
```

## Find the K780 Device ID

```bash
cat /proc/bus/input/devices | grep -A5 -i "logitech\|k780"
```

Look for the `Sysfs` line — the ID is in the format `XXXX:XXXX` (vendor:product).

For the K780, this was: **`046d:b33b`**

## Create the Config

Create `/etc/keyd/k780.conf`:

```ini
[ids]
046d:b33b

[main]
mute = f10
volumedown = f11
volumeup = f12
```

## Apply the Config

```bash
sudo keyd reload
```

## Notes
- The config is scoped to the K780 only via its device ID, so other keyboards are unaffected.
- keyd runs as a systemd service and starts automatically on boot.
- To check the service status: `sudo systemctl status keyd`
- If the K780 device ID ever changes (e.g. after re-pairing), re-run the `cat /proc/bus/input/devices` command to confirm it.

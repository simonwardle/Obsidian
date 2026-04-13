
## Overview

TLP is a power management tool for Linux that optimises battery life and thermal performance. It runs as a background service and automatically switches between AC and battery power profiles.

## Installed Packages

- **tlp** — core power management daemon
- **tlp-rdw** — radio device wizard (manages Wi-Fi, Bluetooth, etc. on dock/undock)
- **tp-smapi-dkms** — ThinkPad hardware interface kernel module
- **acpi-call-dkms** — kernel module for battery threshold management on newer ThinkPads

## Battery Charge Thresholds

Charge thresholds help preserve long-term battery health by limiting how much the battery charges. The current configuration is:

- **Start charging at:** 75%
- **Stop charging at:** 80%

This means the battery will only begin charging when it drops below 75%, and will stop once it reaches 80%. The battery will not actively discharge if it is already above the threshold — it will naturally drain over time during use.

### Editing Thresholds

Edit the TLP configuration file:

```bash
sudo nano /etc/tlp.conf
```

Find and adjust these values:

```
START_CHARGE_THRESH_BAT0=75
STOP_CHARGE_THRESH_BAT0=80
```

After making changes, apply them with:

```bash
sudo tlp start
```

## Current Battery Info

- **Manufacturer:** Celxpert
- **Model:** 5B10W13959
- **Cycle Count:** 202
- **Design Capacity:** 94,000 mWh
- **Current Full Capacity:** 79,950 mWh
- **Battery Health:** 85.1%

## Useful Commands

| Command | Description |
|---|---|
| `sudo tlp-stat` | Full status report (all categories) |
| `sudo tlp-stat -b` | Battery info and charge thresholds |
| `sudo tlp-stat -s` | System info and TLP status |
| `sudo tlp-stat -t` | Temperature readings |
| `sudo tlp-stat -p` | CPU info and frequency scaling |
| `sudo tlp start` | Apply/reload TLP configuration |
| `sudo tlp bat` | Force battery power profile |
| `sudo tlp ac` | Force AC power profile |

## Service Management

```bash
# Check TLP service status
sudo systemctl status tlp.service

# Enable TLP to start on boot
sudo systemctl enable tlp.service

# Start TLP service
sudo systemctl start tlp.service

# Restart TLP service
sudo systemctl restart tlp.service
```

## Notes

- TLP manages power profiles automatically — no manual intervention is needed for daily use.
- The main customisation worth doing is setting battery charge thresholds (as above).
- The `tp-smapi-dkms` and `acpi-call-dkms` packages are kernel modules that work behind the scenes with TLP to enable ThinkPad-specific features. You don't interact with them directly.
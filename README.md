# RouterFS - your home router as folders in Total Commander

A file system plugin (WFX, 32 and 64 bit) for home routers. The plugin is brand-neutral; each kind of router is a small driver.

| Driver | Status |
|---|---|
| **Xiaomi / Redmi**, stock firmware | login and device list tried on a Mi Router 4A (firmware 3.0.24) |
| **OpenWrt** (ubus / rpcd, LuCI images) | **experimental**: tried only against a test imitation, not on a real OpenWrt router |
Version **0.3** · freeware · [Download](https://github.com/sergiokapone/tc-routerfs/releases/latest)

> **Early version.** The Xiaomi driver was developed with a Mi Router 4A (firmware 3.0.24), on which login and the device list work. The OpenWrt driver is experimental and has never run on a real router.
> The commands that change settings have so far been tried only against a test imitation of the router.
> The router's web API is unofficial, so other models and firmware versions may behave differently.

## What it does
| Folder / row | |
|---|---|
| **Devices** | who is connected: IP, link (LAN, 2.4 GHz, 5 GHz), speed, time online. **Enter** blocks or allows the Internet, **Shift+F6** gives a device your own name |
| **Wi-Fi** | turn a network on or off, change its name or password, **QR code** for a phone |
| **Network** | WAN, LAN and DHCP, port forwarding, UPnP (read only) |
| **Router overview** | model, firmware, uptime, CPU, memory, traffic, WAN address |
| **Reboot**, **Web page**, **Settings** | |

- Every change of the router settings asks first (renaming a device does not).
- **F3** on a row shows its details, or tells what Enter would do.
- The plugin will not block the computer it runs on.
- The admin password is kept by Total Commander's password manager, not in the plugin's ini.
- Interface: English, Ukrainian, Russian (follows Total Commander). Dark and light theme.

## Install
Open `RouterFS-0.3.zip` in Total Commander and press Enter: TC offers to install the plugin.
Then open *Network Neighborhood* → **Router**. The password is asked when you first enter a folder.

The router address is the default gateway of the computer; another one can be set in **Settings**, where you can also force a driver (`Backend=auto | xiaomi | openwrt`).
OpenWrt: log in as `root` (or set `User=` in the ini); changes go through `uci` and a reload of the service. Device names are kept by the plugin, not written to the router.

## Limits
- Xiaomi / Redmi stock firmware only (not OpenWrt, not other makers). Repeaters are not supported.
- The guest network can only be viewed.
- The QR code is made for names and passwords of up to about 60 characters together.

## Reporting a problem
Press **F5** on *Router answers.json* and attach the file to an [issue](https://github.com/sergiokapone/tc-routerfs/issues).
Passwords, keys and the serial number are masked in it, but **device names, MAC and IP addresses, the network name and your
external IP address are not**: look through the file and remove what you do not want to publish.

## Changelog
### 0.3 (2026-12-15)
- Smooth (anti-aliased) buttons and check boxes in the settings window, dark and light theme.
- The version stored in the DLLs matches the release (0.2 still said 0.1.0.0).

### 0.2 (2026-12-11)
- Brand-neutral plugin with drivers; new experimental OpenWrt driver; settings `Backend` and `User`.

### 0.1 (2026-12-08)
First release.

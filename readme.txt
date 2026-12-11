RouterFS 0.2 - home router as a file system in Total Commander (drivers: Xiaomi / Redmi stock firmware, OpenWrt)
Freeware, see LICENSE.txt.  https://github.com/sergiokapone/tc-routerfs

EARLY VERSION: the Xiaomi driver: login and the device list work on a Mi Router 4A (firmware 3.0.24).
The OpenWrt driver is EXPERIMENTAL: it has been tried only against a test imitation, never on a real router. The commands that
change settings have so far been tried only against a test imitation of the router. The web API of the
router is unofficial; other models may behave differently.

Install: open the zip in Total Commander and press Enter. Then: Network Neighborhood > Router.

Devices         IP, link, speed, time online. Enter: block / allow the Internet. Shift+F6: own name.
Wi-Fi           on / off, name, password, QR code for a phone.
Network         WAN, LAN and DHCP, port forwarding, UPnP (read only).
Root            router overview, log in, reboot, web page, router answers, settings.

F3 shows details or tells what Enter does. Every change of the router settings asks first
(renaming a device does not). The admin password is kept by TC's password manager.

Settings: the "Settings" row, or RouterFS.ini (see RouterFS.ini.example).

Problems: F5 on "Router answers.json" and attach it to an issue. Passwords, keys and the serial number
are masked, but device names, MAC / IP addresses, the network name and your external IP are NOT:
check the file before you publish it.

# OpenWrt WiFi Voucher System + CAKE

**White-label captive portal · Voucher generator · Optional bandwidth management**

A single copy-and-paste installer for technically experienced hotspot operators evaluating time-based guest WiFi on compatible OpenWrt and FriendlyWrt routers.

**v1.1 Early Access — $29.99 USD**

[**Buy the complete installer and guide on Payhip →**](https://payhip.com/b/ZlKyp)  
[Customer support and feedback](https://payhip.com/BandaweDigital/contact)

> This repository is the public product showcase and feedback hub. The installer ZIP is distributed through the Bandawe Digital store, not hosted here.

## Features

| Feature | Description |
| --- | --- |
| Voucher generator | Batches of up to 500 unique nine-character codes |
| Access duration | 10, 45, 60, 90, 120, 360, 1200, 1440 or 43200 minutes |
| Device management | View available session time and data usage, disconnect, block or unblock devices |
| MAC association | Controlled reassociation when the previous device is no longer listed by openNDS; not a permanent hardware identity |
| Storage | Local persistent voucher database and private backups |
| White label | Neutral Guest WiFi login page and editable shell source |
| Bandwidth tools | Optional fixed CAKE SQM and adaptive cake-autorate v3.2.1; disabled by default |

## One command opens the voucher menu

After a successful fresh installation, connect to your router through root SSH and type:

```sh
voucher
```

Select your voucher duration and number of codes to create. Give or sell the generated codes to your WiFi customers, who enter them on the guest captive portal.

**Illustrative menu preview (selected options, not a live screenshot):**

```text
Guest WiFi | Vouchers
  1   10 minutes          2   1 hour
  3   2 hours             6   24 hours
  7   30 days             8   Last 10 codes
 13   Device usage       15   Block MAC
 18   90 minutes         19   45 minutes
 20   Bandwidth tools    21   Delete all codes
```

[See the product cover and full details](https://payhip.com/b/ZlKyp).

## Requirements before buying

- Compatible OpenWrt or FriendlyWrt 24.10 router with opkg and openNDS 10.3.x available.
- Existing isolated IPv4 guest bridge with DHCP and internet access.
- Root SSH, independent management connection, full off-device configuration backup and a spare test router.
- Fresh setup only. Do not install over an existing working hotspot.
- Optional CAKE requires suitable hardware and operator-selected WAN interfaces and rates; it may reduce peak throughput. No guaranteed speed or equal bandwidth.

This is a command-line application, not a web administration dashboard. Voucher time runs from first activation, including while disconnected. No physical router, internet subscription or customer-payment integration is included.

### Early-access status

The seller tested the original system and reported installing the combined version. Local shell and simulated functional checks passed. Full physical-router validation of the exact packaged version, live CAKE, firewall and reboot persistence, and an independent security audit remain incomplete. Evaluate on a spare router before production use.

## What the paid download includes

- One editable copy-and-paste shell installer with the voucher launcher.
- Setup instructions, pre-deployment checklist, validation notes and support template.
- GPL license and upstream notices.

Dependencies are retrieved from their respective upstream sources. The price is for the integrated package and documentation, not exclusive rights to upstream software.

[**Get the v1.1 Early Access package — $29.99 USD**](https://payhip.com/b/ZlKyp)

## Support and feedback

For order or installation help, use the [Bandawe Digital contact page](https://payhip.com/BandaweDigital/contact). General feedback and suggestions are welcome through [GitHub Issues](https://github.com/Blackman25/openwrt-wifi-voucher-system/issues).

Include router model, firmware/openNDS versions, product version, reproduction steps and redacted errors. Never post passwords, active voucher codes, customer records, private keys, full router backups or order references in public issues. No fixed response time or lifetime support commitment is promised.

## License and attribution

The downloadable modified installer source is distributed under **GPL-2.0-or-later**. Recipients retain their GPL rights to use, modify and redistribute covered code. This documentation-only repository does not contain the installer.

The system builds upon [openNDS](https://github.com/openNDS/openNDS), [OpenWrt](https://openwrt.org/) and optionally [cake-autorate](https://github.com/lynxthecat/cake-autorate). Third-party components retain their respective licenses and notices. Bandawe Digital is independent and not affiliated with or endorsed by those projects or internet providers.

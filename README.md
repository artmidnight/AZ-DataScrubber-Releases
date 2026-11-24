<img src="logo.png" width="96" alt="AZ DataScrubber logo">

# AZ DataScrubber

A Windows desktop app that removes disconnected, invalid, business and TPS numbers from UK lead files.
The source code is private; this page has the installer.

**Download:** get the latest `AZDataScrubber-Setup-x.y.z.exe` from [Releases](../../releases/latest).

![AZ DataScrubber in action](docs/demo.gif)

## What it does
- Checks your lead files for disconnected / invalid, business and TPS (Telephone Preference Service) numbers.
- Writes Clean, Flagged, Combined, NOTonTPS, ON-TPS, Combined-NOTonTPS-and-OnTPS and Clean-NOTonTPS files.
  Clean-NOTonTPS is the file to dial: not disconnected and not on TPS.
- Thousands of files in minutes.
- Matches numbers however they are written (`1142352270`, `01142352270`, `+44 114 235 2270`).
- Finds the phone column by itself. Reads CSV, TXT, Excel and ODS. Drag and drop files from Explorer.
- Business numbers can be marked Business instead of Disconnected.
- Light and dark theme and a built-in *How to use* guide.

## Screenshots
| Summary after a run | Dark theme |
|---|---|
| ![Summary](docs/summary-light.png) | ![Dark theme](docs/summary-dark.png) |

| Finished |
|---|
| ![Finished](docs/finished.png) |

*Screenshots use made-up demo data. The phone numbers are from Ofcom's ranges reserved for TV and drama.*

## Updates
When a new version is out, the app offers **Update now** / **Update later** when it opens.

## Getting a licence
The app needs a licence key from Art Midnight. Open the app and follow the steps on the screen, or email
**devartmidnight@gmail.com**.

## Permission required
AZ DataScrubber is proprietary software. You may install and use it only with permission from
**Art Midnight**. See [LICENSE.txt](LICENSE.txt).

## Support the developer
AZ DataScrubber is made by **Art Midnight**. If it saves you time, a tip keeps updates coming. Thank you!

☕ **[Buy me a coffee](https://buymeacoffee.com/artmidnight)**

The same QR codes are in the app: click **☕ Support** at the top of the window (or **About → Support the developer**),
with a **Save QR image** button.

<table>
  <tr>
    <td align="center"><a href="https://buymeacoffee.com/artmidnight"><img src="docs/support/buymeacoffee.png" alt="Buy Me a Coffee QR code" width="170" /></a><br /><b>Buy Me a Coffee</b></td>
    <td align="center"><img src="docs/support/gcash.png" alt="GCash QR code" width="170" /><br /><b>GCash</b></td>
    <td align="center"><img src="docs/support/gotyme.png" alt="GoTyme Bank QR code" width="170" /><br /><b>GoTyme Bank</b></td>
    <td align="center"><img src="docs/support/paypal.png" alt="PayPal QR code" width="170" /><br /><b>PayPal</b></td>
    <td align="center"><img src="docs/support/usdt.png" alt="USDT TRC20 QR code" width="170" /><br /><b>USDT (TRON, TRC20)</b></td>
  </tr>
</table>

USDT address (TRON network, TRC20 only): `TLU6HakguhCEtb7dpkzppDinqnMR8NPKFs`
Send only USDT on the TRON (TRC20) network. Other coins or networks will be lost.

Only use these QR codes from the app or this page.

## Contact and support
Questions, permission to use the app, or support: **[devartmidnight@gmail.com](mailto:devartmidnight@gmail.com)**

Want a **custom app or automation** for your business or personal use? Email the same address and tell me what you need.


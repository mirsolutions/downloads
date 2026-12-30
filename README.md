# ERIC and Balloon Studio: installers

Official Windows installers for **ERIC** and **Balloon Studio** by Mir Solutions LLP, Pune, India. This repository holds the signed installers only; there is no source code here.

Both apps read engineering drawings **on your own Windows PC**. They were built offline on purpose: no upload, no account, no telemetry. Your drawings never leave your computer.

| App | What it does | Download | User guide |
| --- | --- | --- | --- |
| **ERIC** | Turns engineering drawings and whole RFP packages (PDF, DXF, DWG, scans, ZIP) into a checked bill of materials, with the page each value came from. Compares revisions, drafts quotes, exports to Excel, CSV or an ERP-ready file. | [Latest ERIC installer](https://drawingops.com/download/eric) | [drawingops.com/guide/eric](https://drawingops.com/guide/eric) |
| **Balloon Studio** | Balloons engineering drawings automatically (dimensions, tolerances, GD&T, threads, finishes, notes, with drawing zones), checks the drawing, and builds the ballooned PDF and an Excel inspection report. Seven disciplines. | [Latest Balloon Studio installer](https://drawingops.com/download/balloon-studio) | [drawingops.com/guide/balloon-studio](https://drawingops.com/guide/balloon-studio) |

Each app has a **5-day free trial** with every feature and needs no card. Windows 10 or 11, 64-bit. Prices and licences: [drawingops.com](https://drawingops.com).

## Check an installer before you run it

1. Right-click the downloaded file, choose **Properties**, then **Digital Signatures**. The signer must be **Mir Solutions LLP**. If it is not, do not run it.
2. Optionally, compare the file's SHA-256 with the one in the [release notes](https://github.com/mirsolutions/downloads/releases). In PowerShell: `Get-FileHash .\ERIC-Setup-1.2.3.exe -Algorithm SHA256`.

## What the apps connect to

Both apps make a licence time check over the internet that carries no drawing data. ERIC also contacts an AI service, but only if you add your own key. Every connection is listed for IT approval on [What leaves your PC](https://drawingops.com/what-leaves-your-pc).

## Questions

See the user guides above, or write to hello@mirsolutions.in.

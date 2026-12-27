<p align="center"><img src="images/icon.png" width="112" alt="Space Drop icon"></p>

<h1 align="center">Space Drop</h1>

<p align="center"><strong>Inspired by AirDrop. Made for Android and Windows.</strong><br>Hold two devices together, and your photo glides across in its original quality.<br>Free. No cable, no cloud, no account, no ads.</p>

<p align="center">
  <a href="https://github.com/Robin-R-G/Space-Drop/releases/latest/download/Space-Drop.apk"><strong>Download for Android</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Robin-R-G/Space-Drop/releases/latest/download/Space-Drop-Setup.exe"><strong>Download for Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="Space-Drop-Guide.pdf"><strong>Guide with pictures (PDF)</strong></a>
</p>

<p align="center">
  <img src="images/1-home.jpg" width="180" alt="Home screen: choose photos, take one, or pick files">
  <img src="images/2-light.jpg" width="180" alt="White light when a photo arrives">
  <img src="images/3-question.jpg" width="180" alt="A preview, and the choice to accept or decline">
</p>

> **This is a test version (0.10.0).** Sharing on the same Wi-Fi works in tests between a Samsung phone and a Windows 11 laptop, and from the Samsung to a Redmi phone. Sharing between two phones that are *not* on the same Wi-Fi is new and has not been confirmed between two real phones yet. Please [say what happened](https://github.com/Robin-R-G/Space-Drop/issues) if something does not work.

## What it does

- **Hold them together.** Choose photos, videos or files, then hold the devices close or tap a name. A burst of soft white light runs over both screens as the files go across, and each side has its own sound.
- **Share from anywhere.** Pick photos or files in your gallery, file manager or another app, tap **Share**, then **Space Drop**. The first time it may be behind **More**.
- **Only the sender opens the app.** On the other phone, a preview comes up by itself, with *Accept* and *Decline*. Nothing is received before *Accept*.
- **Phone and laptop, both ways.** Pair once. From then on, new photos go to the laptop by themselves; a switch on the home screen turns that off.
- **Carries on** where it stopped when the connection drops.
- Up to 4 GB per file.

## What you need

| | |
| --- | --- |
| **Phone** | Android 7 or newer. Android 10 or newer to share without the same Wi-Fi |
| **Laptop** | Windows 10 or 11, 64-bit, on the same Wi-Fi as the phone |

Both devices need Space Drop.

## Install on Android

1. Open this page on the phone and tap **Download for Android**.
2. Open the file. Android asks once whether your browser may install apps: allow it, then go back and tap **Install**.
3. Open Space Drop. It asks for its permissions one at a time and says what each is for.
4. To share between two phones, turn on Wi-Fi and Bluetooth on both.

**Updating from 0.9.3 or older?** Turn Bluetooth off and on once afterwards. Older versions could block their own Bluetooth signal, and then other phones could not find yours.

## Install on Windows

1. Download **Space-Drop-Setup.exe** and open it. It installs by itself, which can take a few minutes, needs no administrator, and then opens Space Drop. Later you find it in the Start menu.
2. Windows does not know this app yet and may show a blue warning. If you want to go on, choose **More info**, then **Run anyway**.
3. If Smart App Control is on, Windows may block the installer. Please do not turn that protection off for Space Drop. Try the [ZIP version](https://github.com/Robin-R-G/Space-Drop/releases/latest/download/Space-Drop-Windows.zip) instead: right-click it, choose **Extract All**, then open **Space Drop** in the extracted folder.
4. When Windows Firewall asks, allow Space Drop on the network you use. Otherwise phones cannot reach the laptop.

## Privacy

- Files go straight from one device to the other, encrypted. There is no server, and nobody else gets a copy.
- No account, no ads, no statistics.
- **Once paired, every new photo goes to your laptop**, screenshots included, until you turn that switch off.
- When someone offers you a file, their phone sends a small preview along with the question.
- If your Windows Pictures folder is inside OneDrive, OneDrive uploads what lands there. You can choose another folder: right-click the Space Drop icon next to the clock.

## Check your download

The fingerprints (SHA-256) of all files are in the notes of each [release](https://github.com/Robin-R-G/Space-Drop/releases). In PowerShell:

```powershell
Get-FileHash .\Space-Drop.apk
```

Space Drop is inspired by the ease of AirDrop and built from scratch. It is an independent project, not made by, connected to or approved by Apple, and it does not work with AirDrop itself. AirDrop is a trademark of Apple Inc.

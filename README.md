<p align="center"><img src="images/icon.png" width="112" alt="Space Drop icon"></p>

<h1 align="center">Space Drop</h1>

<p align="center">Hold two devices close and the file goes across.<br>Android phones and Windows laptops. No cloud, no account, no ads.</p>

<p align="center">
  <a href="https://github.com/Robin-R-G/Space-Drop/releases/latest/download/Space-Drop.apk"><strong>Download for Android</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Robin-R-G/Space-Drop/releases/latest/download/Space-Drop-Windows.zip"><strong>Download for Windows</strong></a>
</p>

<p align="center">
  <img src="images/1-home.jpg" width="180" alt="Home screen: choose photos, take one, or pick files">
  <img src="images/2-light.jpg" width="180" alt="White light when two devices meet">
  <img src="images/3-question.jpg" width="180" alt="A preview, and the choice to accept or decline">
</p>

> **This is a test version (0.9).** Sharing on the same Wi-Fi works well in tests with one Samsung phone and one Windows 11 laptop. Sharing between two phones that are *not* on the same Wi-Fi is new and has not been tried between two real phones yet. Please [say what happened](https://github.com/Robin-R-G/Space-Drop/issues) if something does not work.

## What it does

- **Hold them together.** Choose photos, videos or files, then hold the devices close or tap a name. White light runs down both screens.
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

## Install on Windows

1. Download the zip, right-click it and choose **Extract All**.
2. Open **Space Drop.exe** in the extracted folder.
3. Windows does not know this app yet and may show a blue warning. If you want to go on, choose **More info**, then **Run anyway**. If Smart App Control is on, Windows may block it completely; please do not turn that off for Space Drop.
4. When Windows Firewall asks, allow Space Drop on the network you use. Otherwise phones cannot reach the laptop.

## Privacy

- Files go straight from one device to the other, encrypted. There is no server, and nobody else gets a copy.
- No account, no ads, no statistics.
- **Once paired, every new photo goes to your laptop**, screenshots included, until you turn that switch off.
- When someone offers you a file, their phone sends a small preview along with the question.
- If your Windows Pictures folder is inside OneDrive, OneDrive uploads what lands there. You can choose another folder: right-click the Space Drop icon next to the clock.

## Check your download

The fingerprints (SHA-256) of both files are in the notes of each [release](https://github.com/Robin-R-G/Space-Drop/releases). In PowerShell:

```powershell
Get-FileHash .\Space-Drop.apk
```

Space Drop is an independent project and not connected to Apple or AirDrop.

# CloudPlay Releases

Public TV app releases for **CloudPlay** (Android TV / Google TV and Samsung TV Tizen).

- **Web App**: [https://cloudplay.toolnplay.com](https://cloudplay.toolnplay.com)
- **Latest Downloads**:
  - [Android TV / Google TV (`CloudPlay.apk`)](https://github.com/ToolNPlay/CloudPlayer-Releases/releases/latest/download/CloudPlay.apk)
  - [Samsung TV Tizen (`CloudPlay-Tizen.zip`)](https://github.com/ToolNPlay/CloudPlayer-Releases/releases/latest/download/CloudPlay-Tizen.zip)

---

## How to Install on Android TV / Google TV
1. Download **`CloudPlay.apk`** on your TV (using a browser or the **Downloader** app) or transfer it via USB / ADB (`adb install CloudPlay.apk`).
2. When prompted, allow **Install unknown apps** for your browser or file manager.
3. Open **CloudPlay** → go to **Sources** → choose **Google Drive**, **Dropbox**, or **OneDrive** → scan the QR code with your phone to connect your own drive.

---

## How to Install on Samsung TV (Tizen 5.0+)
Samsung TVs only install a signed `.wgt` package (do **not** unzip `CloudPlay-Tizen.zip` on the TV).

### Part A — On your Samsung TV
1. Open **Apps** on the TV, press **`12345`** on the remote, and turn **Developer Mode ON**.
2. Enter your **Mac/PC's local IP address**, then restart the TV.

### Part B — On your Mac/PC (in Tizen Studio)
1. Download and unzip **`CloudPlay-Tizen.zip`** on your **Mac/PC**.
2. Open **Tizen Studio** (with Samsung TV & Certificate extensions) and connect to your TV's IP over Wi-Fi.
3. Create a **Samsung TV Certificate Profile** using that TV's **DUID**.
4. Import the unzipped folder into Tizen Studio to build and sign **one `.wgt` file** (`tizen package -t wgt -s "YourProfileName"`), then install it to the TV (`tizen install`).

> **No-Install Option for Samsung TV**: Open **`https://cloudplay.toolnplay.com`** directly in the Samsung TV's built-in **Web Browser** and bookmark it.

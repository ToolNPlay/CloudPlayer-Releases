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
Samsung TVs only install `.wgt` packages signed with that TV's **DUID** (the `.zip` does not auto-execute):
1. On your Samsung TV, open **Apps**, press **`12345`** on the remote, turn **Developer Mode ON**, enter your computer's IP, and restart the TV.
2. In **Tizen Studio** (with Samsung TV & Certificate extensions), connect to the TV and create a **Samsung TV Certificate Profile** that includes your TV's DUID.
3. Unzip **`CloudPlay-Tizen.zip`**, import/package it as a signed `.wgt` (`tizen package -t wgt -s "YourProfileName"`), and install it onto your connected TV (`tizen install`).

> **No-Install Option for Samsung TV**: Open **`https://cloudplay.toolnplay.com`** directly in the Samsung TV's built-in **Web Browser** and bookmark it.

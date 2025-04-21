####  **Issue with installing Ledger Live on Ubuntu 24.04**

Users trying to install Ledger Live on Ubuntu 24.04 may encounter a sandbox error. At this time, we cannot recommend any fully tested or secure workaround. We advise waiting for a fix from Ubuntu.

The Ledger Live app is a safe and easy interface for managing your cryptocurrencies using your Ledger device. Unlike most apps, Ledger Live keeps your data directly on your phone or computer, so there’s no need to sign in using an email and password. All that’s required is your Ledger device.

You can [download Ledger Live](https://www.ledger.com/ledger-live) on your desktop computer or your mobile device, and it works with both [iOS](https://itunes.apple.com/app/ledger-live/id1361671700) and [Android](https://play.google.com/store/apps/details?id=com.ledger.live).

Ledger Live is available on desktop and mobile. While it may be compatible with some iPad models/tablets, we don’t currently support these devices. Furthermore, Ledger Live isn’t supported on virtual machines.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



**Ledger Live Desktop / Ledger Live Mobile**

## Prerequisites

* Own a [Ledger hardware wallet](https://shop.ledger.com/).  
* A computer meeting our [system requirements](https://support.ledger.com/article/4403310017041-zd). 
* Have a USB cable to connect your device. You’ll also need an [adapter](https://www.ledger.com/products/ledger-otg-kit) for USB-C ports.

## Instructions

**Mac installation**

|                  | Minimum requirements  |
| ---------------- | --------------------- |
| Operating system | macOS v10.15 or later |

1. Navigate to [ledger.com/ledger-live/download](https://www.ledger.com/ledger-live/download).
2. Download the Ledger Live application.
3. Double-click the .dmg file you downloaded.
4. Drag and drop the Ledger Live application to the Applications folder.![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404389606417A?oid=00D06000001SxsQ)
5. Start Ledger Live from Launchpad or Spotlight.
6. Depending on your macOS version, the following message displays. Click **Open** to allow the installation.

   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404389606417B?oid=00D06000001SxsQ)

**Windows installation**

|                  | Minimum requirements         |
| ---------------- | ---------------------------- |
| Operating system | Windows 10 (64-bit) or later |

1. Navigate to [ledger.com/ledger-live/download](https://www.ledger.com/ledger-live/download).
2. Download the Ledger Live application.
3. Double-click the Ledger Live executable file you downloaded.
4. If a warning displays, click **Yes** to allow the installation of Ledger Live.![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404389606417C?oid=00D06000001SxsQ)
5. Once the installation completes, click **Finish**.

Note that you may come across the following warning message: “**The app you’re attempting to install isn’t a Microsoft-verified app**” if your system is set to only install apps from the Microsoft Store. Rest assured, you can proceed with the installation of the Ledger Live app. If you have any doubts, you can find instructions on how to verify the authenticity of Ledger Live [here](https://support.ledger.com/article/4404807946001-zd).

**Linux installation**

|                  | Minimum requirements                 |
| ---------------- | ------------------------------------ |
| Operating system | Linux Ubuntu 20.04 (64-bit) or later |

You can install **Ledger Live** on Linux using the command line or the graphical user interface.

### Using the command line

1. Install AppImageLauncher. `sudo apt install software-properties-common sudo add-apt-repository ppa:appimagelauncher-team/stable sudo apt update sudo apt install appimagelauncher`
2. Add and reload the udev rules to allow USB access to your Ledger device:`wget -q -O - `[`https://raw.githubusercontent.com/LedgerHQ/udev-rules/master/add_udev_rules.sh`](https://raw.githubusercontent.com/LedgerHQ/udev-rules/master/add_udev_rules.sh)` | sudo bash`**Note**: Newer versions of Ubuntu 22.04 LTS require adding the following commands after **wget**:`sudo add-apt-repository universe sudo apt install libfuse2`
   Alternatively, you can use **libfuse3** if libfuse2 is not available for your distribution:`sudo apt install libfuse3-3`
3. Navigate to [ledger.com/ledger-live/download ](https://www.ledger.com/ledger-live/download)and download the Ledger Live Linux app. 
4. Go to the **Downloads** folder and open:`ledger-live-desktop-*.AppImage`
5. Click on the button **Integrate and run.** 
   ![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404389606417D?oid=00D06000001SxsQ)

Ledger Live starts! You’re done!

**Note**: If you get a **sand-boxing error**, please run the following command:

```
./ledger-live-desktop-*.AppImage --no-sandbox
```

### Using the graphical user interface

#### Ubuntu 20.04

1. Download the latest AppImageLauncher amd64 deb package from [here](https://github.com/TheAssassin/AppImageLauncher/releases).
2. Go to the **Downloads** folder.
3. Right-click open with “software install”.
4. Navigate to [ledger.com/ledger-live/download](https://www.ledger.com/ledger-live/download)
5. Download the Ledger Live AppImage.
6. Open Ledger Live.

#### Ubuntu 22.04 and later

1. Install Fuse 2:
   * Click [here](https://ubuntu.pkgs.org/22.04/ubuntu-universe-arm64/fuse_2.9.9-5ubuntu3_arm64.deb.html) to download **Fuse 2**.
     Note: Fuse 2 is required to launch Ledger Live.
   * Navigate to your **Downloads** folder.
   * Right-click on the downloaded .deb file and select **Open With Software Install**.
   * Follow the on-screen installation prompts to complete the installation.
2. Install AppImageLauncher:
   Note: AppImageLauncher makes it easier to manage AppImage applications like Ledger Live.
   * [Visit this link](https://github.com/TheAssassin/AppImageLauncher/releases) and download the latest amd64 .deb package.
   * Navigate to your **Downloads** folder.
   * Right-click on the downloaded package and select **Open With Software Install**.
   * Follow the on-screen instructions to install AppImageLauncher.
3. Download Ledger Live:
   * Go to [ledger.com/ledger-live/download](https://www.ledger.com/ledger-live/download).
   * Download the Ledger Live AppImage file.
   * Once the download is complete, navigate to your **Downloads** folder.
4. Launch Ledger Live:
   * Right-click on the Ledger Live AppImage file and select **Open** or double-click it.
   * Follow any prompts to integrate the AppImage with your system if required.
   * Ledger Live should now open. If prompted, ensure you trust the file and grant necessary permissions.

** **Note**: if you are having Ledger device USB connection issues please open the terminal then add and reload the udev rules to allow USB access to your Ledger device:

```
wget -q -O - https://raw.githubusercontent.com/LedgerHQ/udev-rules/master/add_udev_rules.sh | sudo bash
```

## Troubleshooting 

### I am not able to log into Ledger Live with my email

Newer versions of the Ledger Live app now feature a ‘**Log in to Ledger Recover**‘ option during the initial step of the installation process. This option prompts you to enter your Ledger Recover credentials and is specifically designed for subscribers of Ledger Recover, [an optional paid service for Ledger users](https://www.ledger.com/academy/what-is-ledger-recover). If you are **not** a Ledger Recover subscriber, please choose the ‘**Get started**‘ option instead. This will guide you through the standard setup process for Ledger Live. Note that the regular setup does not require an email and password, as Ledger Live is a local application with data stored exclusively on your device.
![](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404389606417E?oid=00D06000001SxsQ)
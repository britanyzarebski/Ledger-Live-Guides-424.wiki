This article will explain how to verify the authenticity of a Ledger Live installation package using [Ledger Live Download Signatures](https://www.ledger.com/ledger-live/lld-signatures) on Windows / macOS / Linux.

## Instructions

**Windows / macOS / Linux**

### Video instructions

[Here](https://youtu.be/w6X6sfPa9zw)

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



### Step-by-step

1. Open your preferred browser and navigate to the [Ledger website.](https://www.ledger.com/ledger-live/download) 
2. Click on **Download the app** and download the Windows installation package onto your computer.
    <img height="302" width="547" alt="images/13582929326493.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404807946001A?oid=00D06000001SxsQ" />
    
3. Once downloaded, locate the installation package on your computer. You can find its path by right-clicking on the package and selecting **Properties**.

   Please remember that it’s important to check the hash of the installation package **before** you go ahead with the installation of the Ledger Live app. The hash check must be performed on the package file since the installed application won’t provide the correct hash value. Follow each step in this guide carefully **before** you install the Ledger Live software.
    <img height="302" width="550" alt="images/13582926773533.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404807946001B?oid=00D06000001SxsQ" /> <img height="305" width="551" alt="images/13583125895453.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404807946001C?oid=00D06000001SxsQ" />
    
4. On your computer, open **Windows PowerShell**.
    <img height="285" width="378" alt="images/9108192241565.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404807946001D?oid=00D06000001SxsQ" />
    
5. In the PowerShell, input the following command to retrieve the SHA-512 hash of the downloaded file\:Get-FileHash “path/to/downloaded/ledger-live/installation/package.exe” -Algorithm SHA512 | Format-List Remember to replace “path/to/downloaded/ledger-live/installation/package.exe” with the specific path noted in step 3. Ensure the path **remains wrapped** in “quotation marks”. <img height="269" width="557" alt="images/13583251764509.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404807946001E?oid=00D06000001SxsQ" />
6. Press **Enter** to initiate the hashing process.
7. Once the hash appears in the console, double-click on it to highlight it and copy it using Ctrl+C.
    <img height="272" width="564" alt="images/13583366024733.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404807946001F?oid=00D06000001SxsQ" />
    
8. Navigate to the [Ledger Live Download Signatures](https://www.ledger.com/ledger-live/lld-signatures) page. Use **Ctrl+F** to open the search function, paste the hash, and press **Enter** to verify.

   If the search returns a hit, it’s a match! 
   Remember, SHA-512 hashes are not case-sensitive so a == A, b == B, etc.

   ![images/9109122759837.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_4404807946001G?oid=00D06000001SxsQ)

#### **The hashes don’t match!**

* Your copy of Ledger Live might not be genuine.
* Please immediately contact [Ledger support](https://support.ledger.com/article/4423020306705-zd), you will be provided with a safe link to install Ledger Live to the latest version.
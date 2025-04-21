Coin Control is an advanced feature granting you more control over your account’s coins by allowing you to select specific UTXOs for spending.

Coin control is **only** available for Bitcoin (BTC) and Bitcoin-like crypto assets such as Litecoin (LTC), Bitcoin Cash (BCH) or Zcash (ZEC). Coin control is not available for crypto assets such as Ethereum (ETH), XRP, Cardano (ADA), and many others.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## Before you start 

* Make sure you have updated Ledger Live through the notification banner or downloaded [the latest version of Ledger Live](https://www.ledger.com/ledger-live/download).
  Note that the Coin Control feature is not available in Ledger Live mobile. 

## Using Coin control 

To use the coin control tool:

1. In **Ledger Live**, navigate to the **Send** tab.
2. Select your **Bitcoin (BTC) account** (or another account that supports Coin Control) and type in the recipient address. Then click **Continue**. 
3. Enter the **Amount** you want to send.
4. Select **Fees** > **Advanced** and type in your desired **Fee amount**.
   [This website](https://mempool.space/) can help you choose the **most optimal fee** for your transaction.
   ![images/5795943378077.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_360015996580A?oid=00D06000001SxsQ)
5. Select **Coin control** then **Continue.**
   ![images/5795877351581.png](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_360015996580B?oid=00D06000001SxsQ)
   The **Coin control** menu appears.  <img height="310" width="421" alt="images/360016270320.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_360015996580C?oid=00D06000001SxsQ" />
6. In the **Coin selection strategy** drop-down list, select one of the following strategies:
   * **Oldest coins first (FIFO):** the default strategy spends the oldest coins first. 
   * **Minimize fees (optimize size):** the strategy spends the lowest number of coins to reduce the byte size of the transaction. This strategy results in a low network fee. 
   * **Minimize future fees (merge coins):** the strategy spends the maximum number of inputs so that a potential price rise does not make smaller coins economically unspendable. Indeed, if the price of a crypto asset increases too much, smaller coins may be worth less than the cost of the network fees to spend them. 
7. *(optional)* Untick the checkboxes of the coins you don’t want to include in the selection. Note that the **Coins to spend** and **Change to return** indicators display how much is spent from and returned to the account. 
8. Click **Done** to return to the **Send** flow to verify and send the transaction.  
   ![images/5796283411741.gif](https://ledgercustomersuccess.file.force.com/file-asset-public/asset_360015996580D?oid=00D06000001SxsQ)

### Understanding coin statuses

The following table describes the different coin statuses: 

| Coin status       | Description                                                                                       |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| Pending           | Coins received in a transaction with 0 confirmation with Replace-By-Fee (RBF) enabled by default. |
| 153 confirmations | Coins were received in a transaction with 153 confirmations.                                      |
You can choose the amount of network fees to include when you create a transaction. The amount of fees affects the processing speed of the transaction.



**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)



## The use of network fees

* The security of a blockchain network generally depends on the amount of work done by miners.
* The miner that proposes the next block of transactions to the network, has to provide proof of the amount of work done to create the block. 
* If the transactions are valid and the proof of work is sufficient, the miner may collect the fees offered in the included transactions, as a reward for the work done.

## Choose your network fees

When [sending crypto assets](https://support.ledger.com/article/4404382228753-zd), the network fees you offer determine your priority in the queue of pending transactions. Miners will prioritize transactions that offer high fees. Choose **high fees** if you require **fast confirmation** or **lower fees** if you can **wait a while to save on fees**.  

For your convenience, Ledger Live dynamically estimates three levels of fees or allows **custom fees** for advanced users:

<img height="684" width="494" alt="images/4414591432977.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_360021039173A.png" />

* **Fast:** the transaction will roughly be included in the next block (about 10 min for Bitcoin)
* **Medium:** the transaction will roughly be included within 3 blocks (about 30 min for Bitcoin)
* **Slow:** the transaction will roughly be included within 6 blocks (about 60 min for Bitcoin)

You can switch between the **standard** fees and the **advanced** fees interfaces in Ledger Live:

<img height="723" width="490" alt="images/4414585067537.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_360021039173B.png" />

Only select the advanced fees interface if you understand what you are doing. Otherwise, your transaction may get [stuck](https://support.ledger.com/article/115005198525-zd) in a queue for an undefined period until it gets dropped.

## Ethereum network fees

For Ethereum and Ethereum-based cryptocurrencies, the network fees are set by the **gas price** and the **gas limit**. Gas is a unit of cost for computing things on the Ethereum blockchain. The more things you need to compute, for example, the more **complex the smart contract** is, the **more computing power you require.**

For example, **transferring ETH will be much cheaper** than transferring/swapping **ERC20** tokens or minting/transferring **NFT** as it involves the execution of the smart contract for these assets.

You decide on two things: how much you’re willing to pay per unit of gas (the gas price), and how much gas you’re willing to spend on a transaction (the gas limit).

Gas price is measured in Gwei which is the smallest unit of Ethereum (ETH). 1 gwei equals 0.000000001 ETH. So, 1 ETH represents 1 billion of gwei. Then Gas limit is the total amount of work you are requesting from miners for your transaction to be processed and broadcasted by the network. Normally, this amount is **preset for you in Ledger Live** and equals 21,000 Gas by default for most transactions. 

Your maximum transaction fee is equal to **gas price x gas limit**. Once the gas limit is reached, you won’t spend more and unused gas will remain on your account. On the contrary, if the gas limit or gas price is not enough, the network will still burn your fees trying to process the transaction but eventually, it will get dropped by the network and the funds will remain on your account.

You can manually increase or decrease the Gas Limit and Gas Price in Ledger Live (for advanced users):

<img height="631" width="493" alt="images/4414585119377.png" src="https://howtoledger.com/wp-content/uploads/2025/04/asset_360021039173C.png" />

It’s hard to say how much Gas Price is needed at different periods since this amount changes constantly. On one hand, during periods of high demand and network congestion, gas prices can reach high amounts and result in very expensive fees for transferring assets like ETH, ERC20 tokens, and NFTs. On the other hand, when the market is calm and very few transactions are performed, the fees can be very low.

Even though the fees are automatically estimated in Ledger Live, you can still refer to a variety of specialized websites that inform the network situation and the recommended gas price at the moment:

* [Etherscan Gas Tracker](https://etherscan.io/gastracker): a good tool provided by [Etherscan](https://etherscan.io/). Updates gas prices every 14 seconds.<img height="369" width="491" alt="images/4414591571345.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_360021039173D?oid=00D06000001SxsQ" />You can see the gwei price for the standard transactions in low, average, and fast modes and the estimated network fee in fiat value ($).
* [ETH Gas.watch](https://ethgas.watch/): this website has a simple user interface and it provides estimated information about Gas Prices from different sources like Etherscan, MyCrypto, and Gas station<img height="273" width="539" alt="images/4414592609425.png" src="https://ledgercustomersuccess.file.force.com/file-asset-public/asset_360021039173E?oid=00D06000001SxsQ" />
# File monetization

Every time a user download your file for the first time they have to pay some amount of $MATIC before the file is being minted into their wallet. The amount of $MATIC / price is set when you mint the file for the first time, the price / amount can be changed any time but you have to pay the gas fee for altering contract state, the price and ownership is saved in the chain for security & protection. After the minting process is confirmed by the network, _**THE $MATIC TOKEN WILL BE FORWARDED TO THE WALLET WHICH USED FOR MINT THE FILE FOR THE FIRST TIME**_ and the amount of $MATIC token to be forwarded will be deducted by CLONE_FEE. There will be no ESCROW Wallet will be used, all transaction will be executed P2P directly & realtime, always monitor for you file url to be alive!!!

`AMOUT_TO_FORWARD = SELLING_PRICE - CLONE_FEE`

CLONE_FEE rate can be viewed from "Fee Structure" menu in the web

## Transfering
This smart contract based on ERC1155 so the file ownership can be transferred but every time a buy transaction is made for this file, the paid token will always forwarded to the wallet which used to mint the file for the first time.
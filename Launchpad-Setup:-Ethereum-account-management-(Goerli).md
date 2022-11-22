1. Create two new Ethereum accounts
    * one for Indexer account to stake GRT in the protocol
    * one for Operator to perform actions on behalf of indexer (allocation management, etc.)

1. Generate mnemonics for the two new Ethereum accounts
    * Visit https://iancoleman.io/bip39/ for a tool that does this
        * Set the "Coin" to "ETH - Ethereum"
        * Click Generate
        * Take note of the mnemonics and all details for the first derived address

1. Fund the accounts
    * Indexer account
        * greater than or equal to 100,000 goerliGRT
        * a bit of goerliETH
    * Operator account
        * a lot of goerliETH

1. Register the two accounts with The Graph's Testnet Network app
    * Visit https://testnet.thegraph.com/
    * Use MetaMask to import the private key for your Indexer mnemonic's first derived account. This will allow us to transact as our Indexer.
    * Navigate to "Indexing" under your profile dropdown menu
    * Click the Stake button and Stake at least 100k GRT (first allowing GRT token access with an approval transaction, followed by the stake transaction)
    * Navigate to "Settings" under your profile dropdown menu, and then to "Operators" in the left hand menu
    * Click the plus symbol, paste in your Operator mnemonic's first derived address, click Add and submit the transaction
    * (optionally) Navigate to other settings to configure profile details

1. Start configuring your host(s) and client device.

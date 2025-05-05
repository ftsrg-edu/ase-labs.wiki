## Starter Project

You may find the starter project in the [`lab-6`](https://github.com/ftsrg-edu/ase-labs/tree/lab-6) branch of the lab repository.

## Tasks

### Task 0: Project Onboarding (0 points)

✏️ Switch to the `lab-6` branch.

The project's current structure is as follows:
- `.vscode`: Contains the VSCode configuration, recommended extensions and settings.
- `contract`s: Contains some prewritten smart contracts.
- `frontend`: Contains a React app that acts as dApp for the smart contracts written in this lab.
- `ignition`: Contains the Ignition modules for the deployment of the smart contracts.
- `scripts`: Contains Hardhat Scripts for automating useful tasks.
- `test`: Contains the tests for this project.
- `.mocharc.json`: Configuration file for Mocha (for testing)
- `.solhint.json`: Configuration file for solhint (for static analysis)
- `eslint.config.mjs`: Configuration file for ESLint (for JS/TS linting)
- `prettier.config.cjs`: Configuration file for Prettier (linting)
- `hardhat.config.ts`: Configuration file for Hardhat.

✏️ Install the project's dependencies with `npm install`. Move inside the `frontend` folder and install these dependencies as well with `npm install`.

✏️ Install the required VS Code dependencies from `.vscode/extensions.json`. Make sure not to install the extensions in `unwantedRecommendations` as they are not compatible with the rest of them :disappointed: 

> [!IMPORTANT]
> Restart VS Code afterwards. 

✏️ Install the Brave browser. Later on, we will use Brave's integrated wallet for this lab. You are free to use any other wallet you want, but the instructions will cover Brave Wallet.

<details>
<summary>Installing Brave on Fedora</summary>

```bash
sudo dnf install dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=https://brave-browser-rpm-release.s3.brave.com/brave-browser.repo
sudo dnf install brave-browser
```

</details>

### Task 1: Simple Auction (3 points)

In the first part of this lab, we are going to develop a simple smart contract that can manage an __open auction__. The general idea of the contract is that everyone can send their bids during a bidding period. The bids include sending compensation (Ether) in order to bind the bidders to their bid. If the highest bid is raised, the previous highest bidder gets their Ether back. After the end of the bidding period, the contract has to be called manually for the beneficiary to receive their Ether.

#### Constructor

The constructor of the auction contract takes two arguments: `_biddingEnd` indicates when the bidding period is supposed to end and `_beneficiary` is the address of the account that will receive the winning bid of the auction.

🧟 [Ownable Contracts](https://cryptozombies.io/en/lesson/3/chapter/2)

✏️ Finish the constructor so that it stores its parameters in the `biddingEnd` and `beneficiary` state variables.

> [!TIP]
> We already created the `beneficiary` state varible for you, create a state variable for the bidding time similarly!

***

#### Bidding

In order to bid in the auction, users have to call the `bid` function and send their bid together with the transaction.
The `bid` function has no arguments, all information (who makes the bid and with what amount) is already part of the transaction. The keyword `payable` is required for the function to be able to receive Ether.

🧟 [Function Declarations](https://cryptozombies.io/en/lesson/1/chapter/7), [Msg.sender](https://cryptozombies.io/en/lesson/2/chapter/3), [Payable](https://cryptozombies.io/en/lesson/4/chapter/1)

✏️ Finish the `bid` function so that it updates the highest bidder (`highestBidder`) and the highest bid (`highestBid`) if the value received exceeds the highest bid. If the bid is too low, then the function should revert.

> [!TIP]
> The contract already contains the `highestBidder` and `highestBid` state variables, use these!

> [!TIP]
> You can access the account who sent the transaction with `msg.sender` and the value sent together with it with `msg.value`.

> [!TIP]
> Use the `revert` statement to revert the transaction. The revert statement will revert all changes in the function execution including it having received the Ether.

***

#### Ending the auction

Whenever the auction ends, we transfer the winning bid to the beneficiary address. This is done by the `auctionEnd` function.

🧟 [Withdraws](https://cryptozombies.io/en/lesson/4/chapter/2)

✏️ Finish the `auctionEnd` function so that it transfers the winning bid to the beneficiary address! Ensure that this can only happen once.

> [!TIP]
> The winning bid is contained in the `highestBid` state variable.

> [!TIP]
> You can ensure that the transfer can only happen once by using the `ended` state variable that contains whether this transfer has happened yet.

> [!TIP]
> You can transfer `amount` Ether to `address` by calling `address.transfer(amount)`.

***

#### Emitting events

Events provide an easy way to notify the applications interacting with our contract about state changes.

🧟 [Events](https://cryptozombies.io/en/lesson/1/chapter/13)

✏️ Declare the following events and emit them when necessary:
   - `HighestBidIncreased(address bidder, uint amount)`: emitted when the highest bid is increased
   - `AuctionEnded(address winner, uint amount)`: emitted when the auction ends

> [!TIP]
> You can declare events with the `event` keyword and emit them with the `emit` keyword. For example, `event A()` and `emit A()`.

***

#### Creating custom errors

Errors in Solidity provide a convenient and gas-efficient way to explain to the user why an operation failed. They have to be used together with the `revert` statement or the `require` function. 

✏️ Declare the `BidNotHighEnough(uint highestBid)` error and modify the `bid` function to revert with this error whenever the amount sent with the transaction is not higher than the highest bid.

✏️ Declare the `AuctionEndAlreadyCalled()` error and modify the `auctionEnd` function to revert with this error if the function was already called before.

> [!TIP]
> You can declare errors with the `error` keyword and use them when reverting with the `revert` keyword. For example, `error Err()` and `revert Err()`.

***

#### Handling the timing constraints

The auction is created with a timestamp marking the end of the bidding period that is set in the constructor. We only want to allow bids during this period and the winner can only be determined once the bidding period is over.

✏️ Declare the `TooLate(uint time)` error and revert the `bid` function with this error if it's called __after__ the end of the bidding period. Indicate using the `time` parameter what the time limit for calling this function was!

> [!TIP]
> You can access the timestamp of the block containing the transaction through `block.timestamp`.

> [!TIP]
> You can declare errors with the `error` keyword and use them when reverting with the `revert` keyword. For example, `error Err()` and `revert Err()`.

✏️ Declare the `TooEarly(uint time)` error and revert the `auctionEnd` function with this error if it's called __before__ the end of the bidding period. Indicate using the `time` parameter when the call should be retried!

***

#### Withdrawing bids that were overbid

We would like to return bids that were overbid to whoever sent them. However, sending back the Ether in the `bid` function by simply using `highestBidder.transfer(highestBid)` is a security risk because it could execute an untrusted contract. It is always safer to let the recipients withdraw their Ether themselves, which is what we are going to implement.

🧟 [Mappings and Addresses](https://cryptozombies.io/en/lesson/2/chapter/2)

✏️ Declare a mapping called `pendingReturns` that maps addresses to their allowed withdrawals and store bids that were overbid in this mapping!

> [!TIP]
> You can create a mapping that maps keys of the `address` type to values of the `uint` type like this: `mapping(address => uint)`.

> [!TIP]
> You can index a mapping the following way: `myMapping[key]`.

✏️ Update `bid` to add the previous highest bid to the previous highest bidder's `pendingReturns`.

✏️ Finish the `withdraw` function so that users can withdraw their corresponding amounts stored in `pendingReturns`. Ensure that the allowed amounts can only be withdrawn once.

> [!TIP]
> `msg.sender` is not of type `address payable` and must be explicitly converted using `payable(msg.sender)` in order use the member function `send()`.

***

#### Using modifiers

Modifiers can be used to change the behavior of functions in a declarative way. For example, you can use a modifier to automatically check a condition prior to executing the function.

🧟 [Function Modifiers](https://cryptozombies.io/en/lesson/3/chapter/3)

✏️ Declare a modifier called `onlyBefore(uint time)` that reverts with the error `TooLate(time)` if called after `time`!

✏️ Update the `bid` function to use the `onlyBefore(uint time)` modifier!

✏️ Similarly to above, declare a modifier called `onlyAfter(uint time)` that reverts with the error `TooEarly(time)` if called before `time` and modify the `auctionEnd` function to use this modifier!

***

#### NFTs

Right now, our auction smart contract is able to collect bids, payout the winning bid to the beneficiary and let the others withdraw their losing bids. The only thing missing is the subject of the auction: a (possibly valuable) NFT.

🧟 [ERC721 Standard, Multiple Inheritance](https://cryptozombies.io/en/lesson/5/chapter/2)

The subject of the auction will be an NFT, which is uniquely identified by its contract's address (`tokenAddress`) and a unique id (`tokenId`). The process of the auction will have multiple stages:

```mermaid
flowchart LR
    anchor1[ ]:::empty
    WaitingForFunding["Waiting for funding"]
    Bidding["Bidding"]
    WaitingForEnding["Waiting for ending"]
    Ended["Ended"]

    classDef empty width:0px,height:0px;

    anchor1 --> WaitingForFunding
    WaitingForFunding -- Transfer NFT --> Bidding
    Bidding -- block.timestamp > biddingEnd --> WaitingForEnding
    WaitingForEnding -- auctionEnd() --> Ended
```

- Waiting for funding: Once a beneficiary creates an auction, they have to transfer the NFT to the auction contract so that it can be transferred to the winning bidder.
- Bidding: Once the NFT is transferred to this contract, the public can place bids on it.
- Waiting for ending: After the bidding time ends, someone has to call the `auctionEnd` function that transfers the NFT to the winner, and the bid to the beneficiary.
- Ended: The auction is over, the owners of the losing bids can withdraw their funds.

First, let us store the necessary information about the NFT.

✏️ Add two new `public` state variables: `tokenAddress` (`address`) and `tokenId` (`uint`).

✏️ Add two additional parameters to the constructor: `_tokenAddress` (`address`) and `_tokenId` (`uint`) that set the previously added state variables.

Then, restrict certain operations to only allow them once the auction has been funded.

✏️ Add a new public view function called `funded` that returns true if and only if the auction has been funded.

> [!TIP]
> The auction is funded, if owner of the NFT is the auction contract. Since we know the address of the NFT contract and the token ID, we can check the balance `IERC721(tokenAddress).ownerOf(tokenId) == address(this)`

✏️ Add a new modifier `onlyFunded` that only executes the function body, if the auction has been funded. Otherwise, it should raise a new custom error `NotYetFunded()`.

✏️ Add the new modifier to the `bid`, `withdraw` and `auctionEnd` functions.

Finally, we need to transfer the auction to the winner of the auction.

✏️ Modify the `auctionEnd` function to transfer the NFT to the winner.


> [!TIP]
> Since we know both the winner and the NFT contract adress and token ID, we can transfer the NFT with: `IERC721(tokenAddress).transferFrom(address(this), highestBidder, tokenId)`


💡 There is a special function at the end: `onERC721Received`. Whenever an ERC721 token is transferred to this contract via the `safeTransferFrom` method ([docs](https://docs.openzeppelin.com/contracts/5.x/api/token/erc721#IERC721-safeTransferFrom-address-address-uint256-bytes-)), this function is called. This function returns a special value (its Solidity selector) to confirm the token transfer. If any other value is returned or the interface is not implemented by the recipient, the transfer will be reverted. The selector can be obtained in Solidity with `IERC721Receiver.onERC721Received.selector`. The rationale behind the existence of this method is that this way a contract can reject NFTs that it cannot handle for some reason (e.g., they are not the subject of the auction), preventing the tokens from being stuck in the contract.

✏️ Modify the `onERC721Received` method, so that it only allows the transfer of the NFT that is the target of the auction.

> [!TIP]
> This function is called by our NFT contract during `safeTransferFrom`, so `msg.sender` should equal `tokenAddress`.

> [!TIP]
> Either create custom errors, or use the `require` statement to revert on errors.

***

#### Factory

The Factory pattern is a design pattern used to create and manage multiple instances of a specific smart contract. A factory contract deploys new contracts on the blockchain and keeps track of the deployed instances, making it easier to manage and interact with them. Typically, a factory contract includes a function that deploys new instances and stores the addresses of the created contracts in an array or mapping.

We have created the skeleton of a factory contract in `AuctionFactory.sol`.

✏️ Finish the body of the `createSimpleAuction` function such that it creates a new `SimpleAuction` instance with the received parameters and stores its address in the corresponding array. Return the address of the created contract.

> [!TIP]
> You can use the `new` keyword to create a new contract instance: `new ContractName(...)`.

> [!TIP]
> You can access the address of a contract instance with `address(...)`.

***

#### Testing our solution

✏️ Compile the smart contract and run the tests provided by us using `npx hardhat compile` and `npx hardhat test test/SimpleAuction.ts`

📋 **CHECK:** Do all tests succeed? If not, then check your implementation.

***

### Task 2: Deployments & DApps (2 points)

We have created a working system of smart contracts in the previous part. In this part, we will work on deploying them. Moreover, we will discuss Wallets that are a crucial part of interacting with a block chain as an end user, and showcase a DApp (decentralized app) that provides a frontend for our system.

#### Test Networks

Blockchain testnets are specialized networks that serve as testing environments for developers to build, test, and deploy blockchain applications safely before launching on the mainnet (main network). These networks replicate the mainnet’s architecture, features, and protocols but operate in a controlled, sandboxed environment, allowing experimentation without financial risk or impacting live assets.

Testnets are crucial in the development lifecycle, especially for decentralized applications and smart contracts, as they help developers detect and fix issues early on. They also support testing different scenarios, including performance under heavy loads, smart contract bugs, and transaction processing. Typically, testnets use a different form of currency (often free and readily available through faucets), which has no real-world value, so users can conduct transactions and test without incurring real costs. Popular testnets include Holešky or Sepolia.

Apart from publicly available testnets, we can start a local network for ourselves as well. It is useful for debugging purposes, or running tests. Hardhat also has an integrated [test network](https://hardhat.org/hardhat-network/docs/overview) that it runs automatically for tests. We can start it in a standalone fassion as well to try out our smart contracts and applications locally.

During this lab, we will use the local Hardhat network.

> [!TIP]
> While it is true that publicly available testnets have faucets available with which the developers can request free funds, there are always limitations. To combat malicious actors accumulating funds rendering the network unusable, faucets usually require authentication (e.g. Google account) or require users to mine the network to receive the requested funds. Moreover, the requestable funds are usually limited.

✏️ Start the local Hardhat network with `npx hardhat node` in a dedicated terminal. This will be a long running task. Make note, that the Hardhat Network has funded 20 accounts with 10.000 ETH to aid in testing.

***

#### Hardhat Ignition

We have a working test network. Now, let us deploy our smart contracts on the network. [Hardhat Ignition](https://hardhat.org/ignition/docs/getting-started#overview) is a declarative system for deploying smart contracts on Ethereum blockchains. The declarative nature of Ignition enables it to execute steps in parallel, manage and recover from errors, resume interrupted or partial deployments, and even adapt to modifications in your modules.

First, let us recall the architecture of the smart contracts:

```mermaid
classDiagram
    direction LR
    class AuctionFactory
    class SimpleAuction
    class IERC721["«interface»\nIERC721"]
    class FtsrgNft
    IERC721 <|.. FtsrgNft
    AuctionFactory ..> SimpleAuction: «create»
    SimpleAuction ..> IERC721: «use»
```

We provided a custom NFT implementation with `FtsrgNft` that we can use for testing purposes. The idea behind this NFT, that this contract only mints one token (`tokenId`: `0`), so it must be valuable :smiley: 

Out of our three contracts, we need to deploy `AuctionFactory` and `FtsrgNft`. We do not need to deploy `SimpleAuction` as `AuctionFactory` was created for this exact purpose.

Now, let us deploy the `FtsrgNft` contract.

🔍 Check out the [documentation](https://hardhat.org/ignition/docs/guides/creating-modules) of Hardhat Ignition to see what you need to do.

✏️ Create `FtsrgNft.ts` under `ignition/modules`. Fill it with the definition of an Ignition module that deploys `FtsrgNft`.

✏️ Deploy `FtsrgNft`
1. Run `npx hardhat ignition deploy ignition/modules/FtsrgNft.ts --network localhost`
1. Make note of the deployed address!
1. Run `npx hardhat ignition deploy ignition/modules/FtsrgNft.ts --network localhost` again.

📋 **CHECK:** Did it deploy anything now? Did the address change?

We have successfully deployed our `FtsrgNft`, but we are yet to mint it!

✏️ Modify `FtsrgNft.ts` under `ignition/modules` to also mint the NFT.

> [!TIP]
> Use the `mintTo` method of `FtsrgNft`

> [!TIP]
> You can use `m.getAccount(0)` to get the address of the deploying account.

💡 A generic rule in Hardhat, that unless specified otherwise, the first account (index 0) always the account that deploys your code.

✏️ Deploy `FtsrgNft` again
1. Run `npx hardhat ignition deploy ignition/modules/FtsrgNft.ts --network localhost`

📋 **CHECK:** Did it deploy anything now? Did the address change?

We have learned how to deploy a contract with Hardhat Ignition, and how to change the deployment as long as the changes are compatible and doable incrementally. Let us deploy `AuctionFactory` in a similar fashion.

✏️ Create `AuctionFactory.ts` under `ignition/modules`. Fill it with the definition of an Ignition module that deploys `AuctionFactory`.

✏️ Deploy `AuctionFactory`
1. Run `npx hardhat ignition deploy ignition/modules/AuctionFactory.ts --network localhost`
1. Make note of the address!

📋 **CHECK:** Why did we get a warning?

We can deploy every contract by hand one-by-one, or we can make use of Ignition's declarative nature and write modules that depend on each other. Since in this case none of the contracts depend on the other, let us create a system module that contains both our smart contracts.

✏️ Create `System.ts` under `ignition/modules`. Fill it with the definition of an Ignition module that deploys both `AuctionFactory` and `FtsrgNft`.

✏️ Deploy the system
1. Run `npx hardhat ignition deploy ignition/modules/System.ts --network localhost`

📋 **CHECK:** Did anything happen?

Incremental and declarative deployment is useful for making sure that we deploy one consistent system. However, during development, we might want to redeploy the whole application. Hardhat Ignition enables us to discard the previous deployment information and start deployment from scratch using the `--reset` argument.

✏️ Deploy the system
1. Run `npx hardhat ignition deploy ignition/modules/System.ts --network localhost --reset`

📋 **CHECK:** Did anything happen? Did the addresses change?

***

#### Wallets (Brave Wallet)

A blockchain wallet is a digital tool that allows users to interact with blockchain networks, enabling them to store, send, and receive cryptocurrencies and digital assets securely, or interact with smart contracts and DApps. Unlike traditional wallets that hold physical money, blockchain wallets manage cryptographic keys—unique pairs of public and private keys—used to verify ownership and authorize transactions on the blockchain.

There are numerous wallets available that each tailor to various needs. There are wallets that integrate with a browser ([Brave Wallet](https://brave.com/wallet/), [MetaMask](https://metamask.io/)), and there are always offline hardware backed wallets as well ([Ledger](https://www.ledger.com/)). During this lab, we will use Brave Wallet that integrates with the Brave Browser and develop an web-based frontend for our blind auction contract that integrates with it.

> [!WARNING]
> This is **NOT** a product endorsement. You should always consider questions about data security, privacy and trust before you choose a wallet you trust with your funds, as if it becomes compromised, you will lost your assets. We did not consider any of these aspects when choosing the wallet.
>
> We chose Brave Wallet for the following reason alone. Blockchains are (usually) permanent, and wallets make use of that fact. When using local development networks, like the Hardhat Network, the wallet needs to be able to "reset" itself because the development networks are often restarted, wiping out the history. Brave Wallet can be "reset" quite easily and reliably.

> [!CAUTION]
> **DO NOT** use the wallet you store your assets in for development. Development usually means that you have to "reset" the network, thus your wallet, meaning you are in constant danger of losing access to your assets without proper backup.

Now, let us configure the Brave Wallet.

✏️ Open up the Brave Browser. Then:
1. Navigate to `brave://wallet` or click the wallet icon in the top-right corner
    1. Create a new wallet (_Need a new wallet?_)
    1. On the _Supported networks_ page click _Deselect all_. Two nets will remain, the _Ethereum Mainnet_ and _Solana Mainnet_.
    1. Create a password and set the auto-lock option for the highest possible value to prevent giving your password constantly (convenience of testing over security)
    1. In the _Save your recovery phrase_ do not click on _Skip_. Save it to disable a warning afterwards. It will ask you for this phrase on the next screen.
    1. You should see your _Portfolio_
1. After you got to the _Portfolio_, navigate to `brave://settings/web3` in a new page (or access _Web3_ from _Settings_)
    1. Add a new _Wallet Network_ with the following settings:
        - _Search network_: Search for `31337` then select `GoChain Testnet
        - After that, start overriding the settigns with the following values
            - _The name of chain_: `Hardhat`
            - _Chain's currency name_: `Ethereum`
            - _Chain's currency symbol_: `ETH`
            - _Chain's currency decimals_: `18`
            - _RPC URLs_: `http://127.0.0.1:8545` (make sure that the radio button is selected as well)
            - Remove the _Block exporer URLs_
    1. Make note of the _Clear wallet transaction and nonce information_ option. You will need it later to reset the wallet.
1. Navigate to _Accounts_ in Brave Wallet
    1. _Import_ an Ethereum account.
        - _Import type_: `Private key`
        - _Private key_: `0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80`
        - _Name this account_: `Hardhat 0`
    1. _Import_ another Ethereum account.
        - _Import type_: `Private key`
        - _Private key_: `0x59c6995e998f97a5a0044966f0945389dc9e86dae88c7a8412f4603b6b78690d`
        - _Name this account_: `Hardhat 1`

💡 Each time you restart your local development network, you need to navigate to `brave://settings/web3` and click on _Clear wallet transaction and nonce information_.

> [!TIP]
> If you remember, `npx hardhat node` emitted 20 account information. We got these private keys from the first two accounts. You can import the others as well if you wish to.

> [!TIP]
> In _Accounts_, under _Hardhat 0_ and _Hardhat 1_ hide the assets apart from _ETH on Hardhat_ to declutter the UI. Do the same in _Portfolio_.

✏️ Now that you have setup your wallet, try out the different features it provides.
1. Use _Send_ to send 1.000 ETH from Hardhat 0 to Hardhat 1.
1. Check out the _Activity_ tab afterwards.
1. Check out the _Transactions_ of both accounts!
1. Import out NFT to _Hardhat 0_:
    - _Select network_: `Hardhat`
    - _Contract address_: From the last deployment
    - _Token ID_: `0`
    - _Token name_: `FTSRG NFT`
    - _Token symbol_: `FTSRG`
1. Send the NFT to _Harhat 1_
1. Check out the _Activity_ tab afterwards.
1. Check out the _Transactions_ of both accounts!

💡 Unfortunately, Brave Wallet will not be able to display nice information about our NFT, as it can only be found on our local network.

***

#### DApps

Up until this point, we have only interacted with the blockchain using custom scripts. To make Web3 applications more available, we will connect a frontend to our smart contracts.

This frontend was created using with React, a popular TypeScript library for building user interfaces, especially well-suited for single-page applications. React’s component-based architecture enables us to create a modular, responsive UI that interacts seamlessly with the blockchain backend.

✏️ Navigate into the `frontend` folder and run the app using `npm run dev`.
1. Open the website on the URL written to the console.
1. Try changing the network and the account in the wallet. You might need to give permission for your site to access your wallet.
1. Simulate an auction
  1. Create a new simple auction with _Hardhat 0_. Let them be the beneficiary, while the target NFT should be the FtsrgNft. You can recover the address from the deployment logs. (The token ID is `0`.)
  1. Transfer the NFT to the auction contract. You can use the GUI to do so.
  1. Place some bids with _Hardhat 0_ and _Hardhat 1_. Make sure, that the latter is the winner.
  1. Forward the clock to simulate the end of the bidding period. You can use a custom helper script for this purpose: `npx hardhat run scripts/deploy.ts --network localhost`
  1. End the auction, and withdraw the funds with _Hardhat 0_ and _Hardhat 1_.
  1. Check in the wallet who owns the NFT.

***

### Task 3: Blind Auction (5 points)

## Extra Task: Reentrancy Attacks (3 IMSc points)
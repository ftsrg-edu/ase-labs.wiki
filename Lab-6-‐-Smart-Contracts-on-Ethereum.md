## Introduction

In this lab, you will explore the fundamentals of smart contracts on the Ethereum blockchain, gaining practical experience through guided implementation and deployment. The lab begins with an introduction to Ethereum's core concepts and the Hardhat development environment, followed by the creation of a simple auction smart contract. You will use Hardhat Ignition to deploy your contracts to a local test network. The lab also introduces Ethereum wallets, enabling interaction with your contracts as real users would. Building on these foundations, the lab concludes with a deeper dive into privacy-preserving mechanisms using the commit-reveal scheme, culminating in the implementation of a blind auction smart contract. Through hands-on exercises and progressive learning, students will develop a solid grasp of smart contract development, deployment, and interaction.

The expected learning outcomes of this session are the following.

 - 🎯 You should have sufficient skill to write simpler smart contracts on Ethereum.
 - 🎯 You should have a solid grasp on the challenges of the deployment of smart contracts.
 - 🎯 You should have some familiarity of the commit-reveal scheme and its significance on public blockchains.

### Notation

> [!TIP]
> The guide is annotated using the following notation.

Regular text: Information related to the laboratory.

💡 Extra insights about the current topic.

✏️ You should perform some specific exercise.

📋 **CHECK:** You should check something and write down your experience.

🔍 You should do some research to continue.

### Mandatory Preparation

- [Solidity: Beginner to Intermediate Smart Contracts](https://cryptozombies.io/en/solidity) course on Cryptozombies - this course provides a gamified introduction to Solidity, the programming language we will use during the lab.

### Suggested Reading

 - [Ethereum](https://ethereum.org/en/learn/): documentation for the Ethereum decentralized blockchain that we will develop for during this lab.
 - [Solidity](https://docs.soliditylang.org/en): documentation for the Solidity programming language that we will use during the lab.
 - [Hardhat](https://hardhat.org/): a flexible and extensible task runner that helps you manage and automate the recurring tasks inherent to developing smart contracts and dApps.
   - [Compilation](https://hardhat.org/hardhat-runner/docs/guides/compile-contracts): how to compile your smart contracts.
   - [Testing](https://hardhat.org/hardhat-runner/docs/guides/test-contracts): how to test your smart contracts.
   - [Hardhat Ignition](https://hardhat.org/ignition/docs/getting-started): how to deploy your smart contracts.
   - [Hardhat Network](https://hardhat.org/hardhat-network/docs/overview): a local test network.
 - [Viem](https://viem.sh/docs/getting-started): a TypeScript library enabling interaction with Ethereum smart contracts.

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

✏️ Finish the constructor so that it stores its parameters in the `biddingEnd` and `beneficiary` state variables.

> [!TIP]
> We already created the `beneficiary` state varible for you, create a state variable for the bidding time similarly!

***

#### Bidding

In order to bid in the auction, users have to call the `bid` function and send their bid together with the transaction.
The `bid` function has no arguments, all information (who makes the bid and with what amount) is already part of the transaction. The keyword `payable` is required for the function to be able to receive Ether.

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

#### Withdrawing bids that were overbid

We would like to return bids that were overbid to whoever sent them. However, sending back the Ether in the `bid` function by simply using `highestBidder.transfer(highestBid)` is a security risk because it could execute an untrusted contract. It is always safer to let the recipients withdraw their Ether themselves, which is what we are going to implement.

✏️ Declare a mapping called `pendingReturns` that maps addresses to their allowed withdrawals and store bids that were overbid in this mapping!

> [!TIP]
> You can create a mapping that maps keys of the `address` type to values of the `uint` type like this: `mapping(address => uint)`.

> [!TIP]
> You can index a mapping the following way: `myMapping[key]`.

✏️ Finish the `withdraw` function so that users can withdraw their corresponding amounts stored in `pendingReturns`. Ensure that the allowed amounts can only be withdrawn once.

> [!TIP]
> `msg.sender` is not of type `address payable` and must be explicitly converted using `payable(msg.sender)` in order use the member function `send()`.

#### Using modifiers

Modifiers can be used to change the behavior of functions in a declarative way. For example, you can use a modifier to automatically check a condition prior to executing the function.

✏️ Declare a modifier called `onlyBefore(uint time)` that reverts with the error `TooLate(time)` if called after `time`!

✏️ Update the `bid` function to use the `onlyBefore(uint time)` modifier!

✏️ Similarly to above, declare a modifier called `onlyAfter(uint time)` that reverts with the error `TooEarly(time)` if called before `time` and modify the `auctionEnd` function to use this modifier!

***

#### Testing our solution

Compile the smart contract and run the tests provided by us using `npx hardhat compile` and `npx hardhat test`. Do all tests succeed? If not, then check your implementation.

✏️ Compile the smart contract and run the tests provided by us using `npx hardhat compile` and `npx hardhat test test/SimpleAuction.ts`

📋 **CHECK:** Do all tests succeed? If not, then check your implementation.

***

### Task 2: Deployments & DApps (2 points)
### Task 3: Blind Auction (2 points)

## Extra Task: Reentrancy Attacks (3 IMSc points)

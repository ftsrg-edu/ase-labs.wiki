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

🧟 Check out the appropriate exercise on Cryptozombies to refresh your memory on Solidity.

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

***

🚧 **Under Construction** 🚧

> [!WARNING]
> The rest of the guide is under construction. However, the information above is enough to prepare for this lab.

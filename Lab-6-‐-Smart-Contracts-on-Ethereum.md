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


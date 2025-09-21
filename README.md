# Decentralized Lottery Smart Contract 🎲

This project demonstrates how to build a decentralized lottery (raffle) smart contract using **Solidity**, **Foundry**, and **Chainlink services**.

## Features

- **Randomness with Chainlink VRF (Verifiable Random Function)**

  - Ensures that the lottery winner is selected in a provably fair and tamper-proof way.

- **Automation with Chainlink Automation (Keepers)**

  - The lottery runs automatically at predefined time intervals without manual intervention.

- **Smart Contract Development with Foundry**

  - Contracts built and tested using Foundry (`forge`), a fast and modern Ethereum development framework.

- **Testing**

  - Unit tests and local simulations using Foundry ensure contract behavior is correct before deployment.

- **Deployment to Sepolia**
  - Contracts can be deployed and tested on the **Sepolia Ethereum testnet**.

---

## Tech Stack

- **Solidity** `^0.8.21`
- **Foundry (Forge/Anvil)** for development & testing
- **Chainlink VRF v2** for randomness
- **Chainlink Automation** for scheduled execution
- **Sepolia Testnet** for deployment & testing

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ahmed-abo-gabel-web3/Foundry--Lottery.git
   cd Foundry--Lottery
   ```

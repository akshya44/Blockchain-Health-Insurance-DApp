<div align="center">
  <h1>Blockchain Health Insurance DApp</h1>
  <p>
    <strong>A decentralized, automated, and transparent health insurance management system leveraging Ethereum smart contracts and IPFS storage.</strong>
  </p>
  <p>
    <a href="https://github.com/akshya44/Blockchain-Health-Insurance-DApp/issues"><img src="https://img.shields.io/github/issues/akshya44/Blockchain-Health-Insurance-DApp" alt="Issues" /></a>
    <a href="https://github.com/akshya44/Blockchain-Health-Insurance-DApp/network/members"><img src="https://img.shields.io/github/forks/akshya44/Blockchain-Health-Insurance-DApp" alt="Forks" /></a>
    <a href="https://github.com/akshya44/Blockchain-Health-Insurance-DApp/stargazers"><img src="https://img.shields.io/github/stars/akshya44/Blockchain-Health-Insurance-DApp" alt="Stars" /></a>
    <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  </p>
</div>

<br />

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Local Environment Setup](#local-environment-setup)
- [Testing and Validation](#testing-and-validation)
- [Future Roadmap](#future-roadmap)
- [Contributors](#contributors)

---

## Overview

Traditional health insurance ecosystems often face challenges such as operational inefficiencies, lack of transparency, prolonged claim settlement durations, and systemic fraud. This project introduces a robust, blockchain-driven alternative designed to overhaul these workflows.

By utilizing **Ethereum smart contracts**, this Decentralized Application (DApp) ensures automated, immutable, and trustless logic execution. Concurrently, **IPFS** is aggressively used for off-chain storage to secure sensitive medical data while mitigating prohibitively high on-chain storage costs.

---

## Architecture

The system is compartmentalized into three primary vectors: the client interface, decentralized backend logic, and off-chain storage.

```mermaid
sequenceDiagram
    participant User as Policyholder (Wallet)
    participant Client as Frontend Application
    participant Storage as IPFS Network
    participant Contract as Ethereum Smart Contract
    participant Admin as System Administrator

    User->>Client: Authenticate via Web3 Provider (MetaMask)
    User->>Client: Purchase Policy / Emit Premium Transaction
    Client->>Contract: execute on-chain `createPolicy()`
    Contract->>Contract: Validate transaction value & data
    Contract-->>Client: Policy successfully minted

    User->>Client: Upload Medical Documentation
    Client->>Storage: Pin document to IPFS
    Storage-->>Client: Return immutable CID (Hash)

    Client->>Contract: Submit Claim containing IPFS CID
    Contract->>Contract: Verify cryptographically & check redundancy

    Admin->>Contract: Review claim parameters (Approve/Reject)
    Contract->>User: Execute automated Ethereum transfer on approval
```

---

## Features

- **Decentralized Policy Management**: Autonomous creation of insurance policies with verifiable, real-time premium transactions.
- **Automated Claim Processing**: Reduces bureaucratic latency by allowing direct on-chain submission and cryptographic eligibility validation.
- **Fraud Mitigation**: Algorithmic checks embedded within the smart contract prevent duplicate or falsified claim submissions.
- **Secure Authentication**: End-to-end user authentication secured natively by cryptographic wallet signatures (e.g., MetaMask).
- **Direct Asset Settlement**: Payouts bypass intermediaries and are transferred directly from the contract to the claimant's wallet.
- **Immutable Audit Trails**: System operations and state changes are permanently ledgered using standard Ethereum event logs.

---

## Technology Stack

The architecture relies on an enterprise-grade Web3 stack:

### Core Infrastructure
- **Ethereum Network (Sepolia/Hardhat)**: Consensus and ledger maintenance.
- **Solidity**: Turing-complete smart contract logic.
- **IPFS (InterPlanetary File System)**: Decentralized, content-addressed storage mechanism.

### Client Application
- **React.js & Vite**: Component-based UI and high-performance build tooling.
- **Ethers.js**: Abstraction layer for blockchain communication and transaction formatting.
- **Tailwind CSS**: Utility-first CSS framework for scalable styling.

### Development & Tooling
- **Node.js**: Asynchronous runtime environment.
- **Hardhat**: Ethereum development environment for compiling, deploying, testing, and debugging software.

---

## Getting Started

### Prerequisites

Ensure the following dependencies are installed securely on your local environment before proceeding:

- [Node.js](https://nodejs.org/en/download/) (v16.x or newer strongly recommended)
- [MetaMask](https://metamask.io/) corresponding browser extension
- [Git](https://git-scm.com/) version control

### Local Environment Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/akshya44/Blockchain-Health-Insurance-DApp.git
   cd Blockchain-Health-Insurance-DApp
   ```

2. **Install core project dependencies:**
   ```bash
   npm install
   ```

3. **Initialize the local Hardhat consensus node:**
   ```bash
   npx hardhat node
   ```
   *(Keep this terminal active as it acts as your local blockchain instance)*

4. **Deploy Smart Contracts:**
   Open a separate terminal window to deploy the compiled binaries to the localized network.
   ```bash
   npx hardhat run scripts/deploy.js --network localhost
   ```

5. **Initialize the Client Interface:**
   ```bash
   npm run dev
   ```

> **Configuration Note:** To interface securely with the local blockchain, authorize MetaMask to connect to `http://127.0.0.1:8545` and import one of the Hardhat-generated private keys.

---

## Testing and Validation

Comprehensive unit and integration evaluations have been conducted to ensure the integrity of the contract implementation. 

- **Primary Network**: Extensively tested on the **Ethereum Sepolia** test network.
- **Verification Vectors**:
  - Valid boundary condition testing on claim approvals.
  - Contract resilience against duplicate submissions and insufficient balance limits.
  - Traceability evaluation utilizing transactional event hash auditing.

---

## Future Roadmap

- **Machine Learning Integration**: Introduce off-chain Oracles capable of parsing and validating medical documents via Computer Vision/OCR.
- **Layer-2 Rollups**: Integrate optimistic rollups (e.g., Arbitrum, Optimism) to exponentially decrease transaction latency and gas overhead.
- **Mobile Client**: Build a complete native application leveraging React Native to expand accessibility.
- **Multi-tenant Consortium**: Evolve architecture to act natively via an enterprise consortium blockchain allowing data federation between multiple hospital networks.

---

## Contributors

* **Akshya Kumar Sahoo** – Systems Architecture and Requirement Analysis
* **Roumya Ranjan Swain** – Smart Contract Protocol Implementation
* **Anwesh Bal** – Client Interface and Wallet Interoperability
* **Sujal Das** – IPFS Subsystem and API Integration
* **Saswat Kumar Behera** – Security Testing and Quality Assurance Assurance

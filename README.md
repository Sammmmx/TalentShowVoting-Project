# TalentShow Voting Contract

## Overview
A decentralized voting system for talent show competitions built in Solidity. Supports weighted voting where judges carry more vote weight than the audience. Handles ties, multiple winners and full voting lifecycle management.

## Contract
- TalentShowVoting.sol — Core voting contract

## Features
- Owner selects judges and finalists before voting starts
- Configurable vote weightage for judges and audience
- Judges automatically get higher vote weight than audience
- One vote per address enforced
- Handles ties — multiple winners supported
- Full voting lifecycle — setup, active, ended states
- Gas optimized — mapping based checks instead of array loops
- Custom errors throughout
- Events on every state change

## Tech Stack
- Solidity ^0.8.26
- Hardhat
- Ethers.js
- Chai

## Getting Started

### Installation
npm install

### Run Tests
npx hardhat test

### Deploy
npx hardhat ignition deploy ignition/modules/TalentShow.js --network sepolia

## Deployed Contract
- Network: Sepolia Testnet
- Address: 0x2D338f3ebD1dC0B5456AAe71cdFAdF8Be3d3CfdC
- Verified on: Etherscan - https://sepolia.etherscan.io/address/0x2D338f3ebD1dC0B5456AAe71cdFAdF8Be3d3CfdC)

## Test Coverage
Tests passing covering:
- selectJudges and selectFinalists access control
- inputWeightage validations
- startVoting requirements
- castVote with judge and audience weight
- endVoting and winner calculation
- Tie handling with multiple winners
- showResult before and after voting ends
- Event emission for all functions

## License
MIT

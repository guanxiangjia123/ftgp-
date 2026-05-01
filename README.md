# NFTicket — Anti-Scalping NFT Ticketing System

**SEMTM0029 Financial Technology Group Project — Group 18**  
University of Bristol, 2025/26

## Team
- Mingqin Zheng (bf25778)
- Guanxiang Jia (dv25275)
- Zhangqingqiu Gu (dt25803)

## Deployed Contract
- **Network**: Ethereum Sepolia Testnet
- **Address**: `0x544F68a88EF1291a2f3343253F743F4b36FAeb5d`
- **Etherscan**: https://sepolia.etherscan.io/address/0x544F68a88EF1291a2f3343253F743F4b36FAeb5d#code

## Project Structure
```
contracts/       Solidity smart contract (NFTicket.sol)
scripts/         Deployment script (deploy.js)
test/            Hardhat test suite (NFTicket.test.js)
frontend/        React + Vite frontend application
  src/
    pages/       Admin.jsx, Home.jsx, MyTickets.jsx
    components/  BuyModal, TicketCard, Navbar, etc.
    hooks/       useContract.js, useWallet.jsx
    utils/       ipfs.js, entryPass.js, staffInbox.js
    contract/    config.js, NFTicketABI.json
```

## Setup

### Smart Contract (Hardhat)
```bash
npm install
npx hardhat compile
npx hardhat test
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## Tech Stack
- Solidity 0.8.28, OpenZeppelin v5
- Hardhat, Chai (testing)
- React 18, Vite, Tailwind CSS
- ethers.js v6, MetaMask
- IPFS via Pinata
- Ethereum Sepolia Testnet

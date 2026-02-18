# Stelaz
# Stellar DAO Voting Dashboard

[![Stellar Wave Compatible](https://img.shields.io/badge/Stellar%20Wave-Compatible-blueviolet?style=flat&logo=stellar)](https://www.drips.network/wave/stellar)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18.x-61DAFB?logo=react&logoColor=white)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Soroban](https://img.shields.io/badge/Soroban-Smart%20Contracts-orange?logo=stellar)](https://stellar.org/soroban)

A modern, responsive frontend dashboard for viewing and interacting with **DAO governance proposals** on the Stellar network (via Soroban smart contracts). Visualize voting results, proposal status, voter turnout, and on-chain metrics in real-time. Built for Stellar ecosystem projects (e.g., insured platforms, remittance DAOs, community funds) participating in Drips Wave programs.

This module focuses on delivering high-impact, merge-friendly features for Stellar Wave sprints — clear UI components, clean data fetching, and extensible hooks for future Soroban integrations.

## ✨ Features

- **Proposal List** — Paginated view of active/closed proposals with status badges (Active, Passed, Rejected, Executed).
- **Voting Interface** — Interactive vote casting (For/Against/Abstain) with wallet connection (e.g., Freighter/Albedo).
- **Results Visualization** — Real-time charts:
  - Pie chart: Vote distribution (% For/Against/Abstain).
  - Bar chart: Voter turnout over time.
  - Line chart: Proposal support trend (if historical data available).
- **Proposal Details Page** — Description, proposer info, voting power breakdown, quorum status, execution details.
- **Responsive Design** — Mobile-first UI with dark/light mode support.
- **Soroban Integration Ready** — Hooks for querying contracts (proposals, votes, voter weights) via Stellar SDK + Soroban RPC.
- **Error Handling & Loading States** — User-friendly feedback for network issues, insufficient balance, or expired votes.

## 🏗️ Tech Stack

- **Frontend Framework**: React 18 + TypeScript
- **State Management**: Zustand (lightweight) or React Query for data fetching
- **UI Library**: Tailwind CSS + shadcn/ui (or Radix UI primitives)
- **Charts**: Recharts or Chart.js
- **Blockchain**: @stellar/stellar-sdk + Soroban client (@stellar/stellar-sdk-soroban)
- **Wallet**: @stellar/freighter-api (or @airgap/it-stellar-wallet)
- **Build Tool**: Vite

## 🚀 Quick Start

1. **Clone the repo**
   ```bash
   git clone https://github.com/yourusername/stellar-dao-voting-dashboard.git
   cd stellar-dao-voting-dashboard

   npm install
# or
yarn install

VITE_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org  # or mainnet
VITE_HORIZON_URL=https://horizon-testnet.stellar.org
VITE_CONTRACT_ID=your_dao_contract_id_here  # Soroban contract address

npm run build

src/
├── components/         # Reusable UI (ProposalCard, VoteButton, ChartWrapper)
├── hooks/              # Custom hooks (useProposals, useVote, useVoterTurnout)
├── pages/              # Route-based pages (ProposalsList, ProposalDetail)
├── services/           # Soroban/Stellar interactions (contract queries, tx submission)
├── types/              # TypeScript interfaces (Proposal, Vote, Voter)
├── utils/              # Helpers (formatXLM, calculateQuorum)
└── App.tsx             # Root with routing & providers

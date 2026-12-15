# DRENA Network

**Development stage** · Solana Devnet

I’m building a platform where a community organizer can define a campaign, verify contributions and connect completion milestones to rewards. The core design challenge is deciding what counts as a completed action and how to keep a record of it.

## How a campaign works

1. An organizer creates a **Space** and configures tasks in the **Campaign Builder**.
2. The **Quest Engine** tracks progress. The milestone design includes thresholds of 1, 3, 5, 10 and 20 completed actions.
3. The verification layer checks eligible contributions, including supported on-chain activity.
4. The **Rewards Engine** uses verified progress to determine eligibility for rewards.

## Publishing a Space

Creating a draft and publishing it are distinct steps. The Devnet prototype uses a payment intent followed by a transaction check and a receipt. I tested the flow with Phantom and Solflare and used two RPC sources to verify transaction data.

The test configuration uses **5 Devnet SOL** for publication. This is a test-network amount. The publication flow has not been presented here as a mainnet release.

## Implementation notes

The web application uses Next.js with PostgreSQL and Prisma. Development has covered the builder interface, action verification, reward logic, review of security-sensitive flows and wallet integration.

## Next questions

How should the product handle a delayed receipt, a repeated submission or two verification sources that disagree? I’m also exploring contributor reputation and additional forms of cross-community participation.

# Progress (resume from:)

Topic: Blockchain and crypto
Target level: 4/5 per subskill (skill default)
Phase: diagnostic (5 questions, one at a time; no teaching until it is done)
Last updated: 2026-12-25

## Branch A: how blockchains work (current)

Levels are not assessed yet.

1. The problem: digital money without a trusted middleman
2. Cryptographic hash functions
3. Public keys and digital signatures
4. Transactions and state (who owns what)
5. Blocks and the chain
6. Consensus (proof of work, proof of stake, forks, finality)
7. Incentives and attacks

## Branch B: what's built on top (later)

Ethereum and smart contracts, tokens and stablecoins, DeFi, scaling (L2s),
security and scams.

## Pending question (diagnostic 4)

"Suppose they settle it by majority vote. Every computer gets one vote, Bob or Carol,
and the most votes wins. Anyone can join the network, with no sign-up or ID check.
Alice wants to cheat. How could she break this vote?"

Then diagnostic 5 (last): hashes and tampering with old history (subskills 2 and 5).

## Misconceptions and notes

- D1 (subskill 1): correct. Identified reuse of the same digital money and the
  bank as the single party that records and updates balances.
- D2 (subskill 3): named private-key signing. Not yet probed: how others verify it,
  and why the signature cannot be forged or reused.
- D3 (subskill 6): partial. Saw that the ledgers diverge and that keepers must share
  transactions and agree on one source of truth. Gave no mechanism for how they agree.
- Learner does not want auto-suggested prompts (disabled in `.claude/settings.json`).

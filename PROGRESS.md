# Progress (resume from:)

Topic: Blockchain and crypto
Target level: 4/5 per subskill (skill default)
Phase: diagnostic (about 4 questions, one at a time; no teaching until it is done)
Last updated: 2026-12-23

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

## Pending question (diagnostic 3)

"Alice has exactly 5 coins. She signs one message giving them to Bob and another
giving the same 5 coins to Carol, and sends both at once. Both signatures are valid.
Some of the thousands of list keepers hear Bob's message first, others hear Carol's
first. What happens, and how could they all end up agreeing without anyone in charge?"

## Misconceptions and notes

- D1 (subskill 1): correct. Identified reuse of the same digital money and the
  bank as the single party that records and updates balances.
- D2 (subskill 3): named private-key signing. Not yet probed: how others verify it,
  and why the signature cannot be forged or reused.
- Learner does not want auto-suggested prompts (disabled in `.claude/settings.json`).

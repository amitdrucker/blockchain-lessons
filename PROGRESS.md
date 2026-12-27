# Progress (resume from:)

Topic: Blockchain and crypto
Target level: 4/5 per subskill (skill default)
Phase: teaching. Diagnostic done. Current focus: subskill 5 (blocks and the chain)
Last updated: 2026-12-27

## Branch A: how blockchains work (current)

Starting levels are provisional, placed from one diagnostic question each at most.

1. The problem: digital money without a trusted middleman: 2/5
2. Cryptographic hash functions: 2/5 (recall check due)
3. Public keys and digital signatures: 2/5
4. Transactions and state (who owns what): 1/5 (not tested directly)
5. Blocks and the chain: 2/5 (current focus)
6. Consensus (proof of work, proof of stake, forks, finality): 1/5
7. Incentives and attacks: 1/5

## Branch B: what's built on top (later)

Ethereum and smart contracts, tokens and stablecoins, DeFi, scaling (L2s),
security and scams.

## Pending question (teaching, subskill 5)

"There are 1,000 blocks, and each one stores the hash of the block before it. The stranger
changes a payment in block 500 and can't find a change that keeps its hash the same. What
is the first thing that no longer matches? And what could the stranger do to the rest of
the history so that every stored hash checks out again?"

Next step after it: a fully recomputed chain is self-consistent, so how does a newcomer
pick the real one? Leads to consensus. Later, without warning, ask for unprompted recall
of what a hash must guarantee (needed to raise subskill 2 to 3).

## Misconceptions and notes

- D1 (subskill 1): correct. Identified reuse of the same digital money and the
  bank as the single party that records and updates balances.
- D2 (subskill 3): named private-key signing. Not yet probed: how others verify it,
  and why the signature cannot be forged or reused.
- D3 (subskill 6): partial. Saw that the ledgers diverge and that keepers must share
  transactions and agree on one source of truth. Gave no mechanism for how they agree.
- D4 (subskills 6, 7): correct, phrased as a question. One person can run many machines
  and outvote everyone. Not yet probed: what could make votes costly to fake.
- D5 (subskills 2, 5): partial. Knew that a hash commits to all prior history. Placed it
  in each signed transaction; told that it sits in each block, as the previous block's
  hash. Hash definition covers only "short string from larger text"; no properties given.
- Hash check 1 (subskill 2): partial. Found the same-sum attack. Named one-wayness as the
  protection, but that does not stop this attack; collision / second-preimage resistance
  not yet stated (attempt 1).
- Hash check 2 (subskill 2): incorrect. Suggested keeping the hash algorithm secret from
  the attacker. Misconception to clear: the algorithm is public, because everyone must be
  able to verify. Did not address whether 8 reveals the history (attempt 2; explain
  directly if the next attempt also misses, then re-test from another angle).
- Hash check 3 (subskill 2): partial. Said the output should be too complicated to predict
  from the input. Unpredictability is right in spirit, but anyone can run the algorithm.
  Then told directly: public and fast to compute, same input gives same hash, and a
  different input with the same hash must be infeasible to find. Needs unprompted recall
  later before any level rise.
- Hash check 4 (subskill 2): correct. Applied guess-and-check to a 2-character hash, about
  256 tries, infeasible at full length. Slip: wrote 16^256; it is 16^64 = 2^256.
- Learner does not want auto-suggested prompts (disabled in `.claude/settings.json`).

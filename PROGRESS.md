# Progress (resume from:)

Topic: Blockchain and crypto
Target level: 4/5 per subskill (skill default)
Phase: teaching. Diagnostic done. Current focus: subskill 3 (signatures), then subskill 7 (attacks)
Last updated: 2026-12-31

## Branch A: how blockchains work (current)

Starting levels are provisional, placed from one diagnostic question each at most.

1. The problem: digital money without a trusted middleman: 2/5
2. Cryptographic hash functions: 2/5 (recall check due)
3. Public keys and digital signatures: 3/5 (current focus)
4. Transactions and state (who owns what): 1/5 (not tested directly)
5. Blocks and the chain: 3/5
6. Consensus (proof of work, proof of stake, forks, finality): 3/5
7. Incentives and attacks: 2/5

## Branch B: what's built on top (later)

Ethereum and smart contracts, tokens and stablecoins, DeFi, scaling (L2s),
security and scams.

## Pending question (teaching, subskills 3 and 7)

"Last week Bob really did sign a message: 'Bob pays Alice 5'. Alice still has it. She copies
Bob's signature from that message and attaches it to a new one: 'Bob pays Alice 20'. When
the others check it with Bob's public key, does it pass? Why or why not?"

Next: replaying the exact same signed message a second time (leads to subskill 4), then
what a majority attacker can do: undo her own payment to Bob (double spend,
confirmations).

Aim: lead to proof of work, reusing the guess-and-check idea from the 2-character hash
and the fake-voters problem (D4). Later, without warning, ask for unprompted recall of
what a hash must guarantee (needed to raise subskill 2 to 3).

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
- Chain check 1 (subskill 5): correct. Block 501 no longer matches, and the stranger must
  regenerate all later hashes. Raised to 3/5 (with the D5 recall). Not yet probed: that a
  regenerated chain is self-consistent, so hashes alone do not show which is real.
- Consensus check 1 (subskill 6): "don't know". Then told that hashes alone cannot show
  which self-consistent history is real, and given the "hash must start with 00" rule
  with a spare number field (not yet named proof of work or nonce).
- The abstract "00" question had too many parts at once. Asked for a simpler explanation;
  switched to a worked example with real hashes and one small question.
- Consensus check 3 (subskill 6): correct. A changed block needs a new number found by
  trying again. Told the names "proof of work" and "nonce" afterwards.
- Consensus check 4 (subskill 6): not correct for the question asked. Said checking one
  block takes "all the hashes before this block"; mixes checking one block with checking
  the whole history (or with repeating the guesses). Check cost = one hash not yet seen.
- Consensus check 5 (subskill 6): correct after a narrower question. Checking one block
  means running the hash once. Re-check the make/check cost gap unprompted later.
- Consensus check 6 (subskill 6): correct. At equal pace the stranger never closes the gap.
  Raised to 2/5. Not yet stated: pace depends on share of total computing power.
- Consensus check 7 (subskill 6): correct, with some hesitation. Trusts the longer chain
  because its length is evidence of work. Told: precisely, the rule is most total work.
- Fake machines check 1 (subskills 6, 7): incorrect. Said a majority of machines wins, as
  in the one-vote-per-computer system. Misconception to clear: what counts under proof of
  work is guesses per second, not the number of machines (attempt 1).
- Fake machines check 2 (subskills 6, 7): correct but one word ("nope"), no reasoning given.
  Have the learner state the reason in their own words before raising any level.
- Majority attack check 1 (subskills 6, 7): correct, in own words. Clears the "majority of
  machines" misconception. Raised subskill 6 to 3/5 and subskill 7 to 2/5. Did not say why
  computing power is hard to get; told (real hardware and electricity). Proof of stake,
  forks and finality are still untouched.
- Learner asked to step back: who makes a block, what they get, what they control. Told
  directly: mining, reward (new coins plus fees), miners choose and order transactions but
  others reject invalid blocks. Was using "signing" for making a block; distinguished it
  from signing a transaction. Re-check mining versus signing, and the reward, later.
- Forged payment check 1 (subskills 3, 7): incorrect. Thought the others cannot tell that
  Bob did not pay. Did not connect private-key signing (D2) to checking a block (attempt
  1).
- Forged payment check 2 (subskill 3): correct. Bob must sign with his private key and
  others use his public key. Raised to 3/5. Said the public key "opens" the message; told
  that nothing is hidden and the key only checks the signature. Watch for this again.
- Learner does not want auto-suggested prompts (disabled in `.claude/settings.json`).

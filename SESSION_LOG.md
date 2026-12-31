# Session log

## 2026-12-23: session 1

- Set up the course outline (see `PROGRESS.md`).
- Asked diagnostic question 1. Awaiting answer.

### Diagnostic 1: digital money without a bank

- Answer: "you could send endless times money sourcing from a single money. the bank
  controls the whole operation logging and modifying source and target sums"
- Assessment: correct (this is double spending).
- Asked diagnostic question 2. Awaiting answer.

### Diagnostic 2: authorization without a password

- Answer: "alice signs the message with her private key"
- Assessment: right mechanism; verification not yet explained.
- Asked diagnostic question 3. Awaiting answer.

## 2026-12-25: session 2

### Diagnostic 3: conflicting transactions

- Question: Alice signs the same 5 coins to both Bob and Carol; keepers hear them in
  different orders. What happens, and how could they agree with no one in charge?
- Answer: "some computers will increase carlos in their ledgers and some bobs money. in
  order to prevent such mixups they should pass around the transaction and agree on the
  'source of truth'"
- Assessment: partial. Divergence is correct, and so is the need for agreement; how they
  would agree is missing.
- Asked diagnostic question 4 (majority vote). Awaiting answer.

## 2026-12-26: session 2, continued

### Diagnostic 4: breaking a one-computer-one-vote majority

- Question: keepers settle it by majority vote, one vote per computer, and anyone can
  join with no ID check. How could Alice break the vote?
- Answer: "generate multiple instances of machines that will vote?"
- Assessment: correct (this is a Sybil attack).
- Asked diagnostic question 5 (detecting a changed old payment). Awaiting answer.

### Diagnostic 5: detecting a changed old payment

- Question: a stranger sends you the full history with one old payment changed. How could
  the way blocks are built make that easy to detect? What does a hash do, and where does
  it fit?
- Answer: "each signed transaction contains a hash of all the history up until then. a
  hash is a short string repersenting larger text by some algorithm"
- Assessment: partial. Committing to all prior history by hash is the key idea. The hash
  sits in each block, not each transaction, and the properties that make a hash safe are
  missing.
- Diagnostic complete. Set provisional levels (see `PROGRESS.md`), overall 11/35.
- Started teaching subskill 2. Asked the "sum of amounts" hash question. Awaiting answer.

### Hash functions, check 1: the "sum of amounts" hash

- Question: if the hash is the sum of all payment amounts, how could the stranger change
  the history without being caught, and what must a real hash guarantee to stop that?
- Answer: "modify the sums as long as the total sum remains the same. a real hash has to
  be one directional. x->y but y cannot lead to x"
- Assessment: partial. The attack is correct. One-wayness is a real hash property, but it
  is not the one that stops this attack. Level stays 2/5.
- Asked whether the sum hash is already one-directional. Awaiting answer.

### Hash functions, check 2: what the attacker has to find

- Question: can you recover the history from the hash 8 alone? In your own attack, what
  did the stranger have to find, and what must a real hash guarantee about that?
- Answer: "he has the find the hash algorithm. perhaps the attacker should not know the
  algorithm?"
- Assessment: incorrect. A secret algorithm would stop honest newcomers from verifying
  too. Level stays 2/5.
- Asked who needs the algorithm, and what must be hard even when it is known. Awaiting
  answer.

### Hash functions, check 3: what must stay hard

- Question: a newcomer must check the hash, and anyone can join, so can the algorithm stay
  secret? If not, what must be too hard for an attacker who knows it?
- Answer: "the algorithm should be very complicated that we could never manage to predict
  it's result by providing input"
- Assessment: partial. Unpredictable output is the right intuition, but anyone can compute
  the result by running the algorithm. Third miss on the target property, so explained it
  directly (hard to find a different input with the same hash). Level stays 2/5.
- Re-testing from another angle: a hash cut to 2 characters. Awaiting answer.

## 2026-12-27: session 2, continued

### Hash functions, check 4: a hash cut to 2 characters

- Question: with only 256 possible hashes, how could the attacker get a changed history
  with the same hash, in about how many tries, and why does that fail at 64 characters?
- Answer: "they could get it if a different input provides hash with the same 2 prefix
  digits. this would take about 256 tries. against 64 chars it would take16^256 tries
  which is too long"
- Assessment: correct, with an exponent slip (16^64, which equals 2^256). Level stays 2/5
  until unprompted recall, because the property had just been explained.
- Moved to subskill 5. Asked about changing block 500 of 1,000. Awaiting answer.

### Blocks and the chain, check 1: changing block 500 of 1,000

- Question: what is the first thing that no longer matches, and what could the stranger do
  to the rest of the history so that every stored hash checks out again?
- Answer: "since block 500 is sealed block 501 will contain a different hash for block 500
  stranger would have to regenerate all hashes"
- Assessment: correct (the hashes stored in blocks 501 to 1,000). Subskill 5 raised from
  2/5 to 3/5; overall 12/35.
- Asked how to tell two self-consistent histories apart, and how to make regenerating
  blocks expensive. Awaiting answer.

### Consensus, check 1: two self-consistent histories

- Question: can the hashes alone tell you which history is real, and what could the
  network demand from every block so that regenerating 500 of them is no longer cheap?
- Answer: "don't know"
- Assessment: not known yet. Level stays 1/5.
- Told that hashes alone cannot decide, then asked a narrower question using a "hash must
  start with 00" rule. Awaiting answer.

## 2026-12-28: session 2, continued

### Consensus, check 2: the "hash must start with 00" rule

- Question: how would you make a block that counts, in about how many tries, and how does
  regenerating 500 blocks compare with checking one?
- Answer: "i don't understand sorry. try explaining a little simpler"
- Assessment: not assessed; the question packed in too much. Level stays 1/5.
- Re-explained with a worked example (number 539 gives a hash starting with 00), then
  asked what happens when the payment in that block is changed. Awaiting answer.

### Consensus, check 3: changing a finished block

- Question: the stranger changes the 5 to a 6 and leaves the number at 539. Will the block
  still count, and if not, what must the stranger do?
- Answer: "he needs to find a number that will result in 00 prevfix hash"
- Assessment: correct. Level stays 1/5 until the idea is used in a new situation.
- Introduced the terms proof of work and nonce. Asked how many hashes it takes to check a
  finished block. Awaiting answer.

### Consensus, check 4: the cost of checking a finished block

- Question: it took 1,316 tries to find the number. How many hashes do you compute to
  check that the finished block follows the 00 rule, and why?
- Answer: "all the hashes before this block?"
- Assessment: not correct for one block. Checking the whole history does need the earlier
  blocks too, but the 00 rule for one block does not. Level stays 1/5.
- Asked for the steps to check just this block. Awaiting answer.

## 2026-12-29: session 2, continued

### Consensus, check 5: steps to check one block

- Question: you have the block's full text and a SHA-256 program. What do you do, step by
  step, to find out whether its hash starts with 00?
- Answer: "run the hash algo with the "alice pays..." string"
- Assessment: correct. One hash is enough. Level stays 1/5 until used in a new situation.
- Asked whether a lone attacker can catch up with the honest chain. Awaiting answer.

### Consensus, check 6: can the stranger catch up?

- Question: the stranger redoes blocks 500 to 1,000 on one computer while thousands of
  honest computers extend the real chain. Can the stranger's chain ever catch up?
- Answer: "if its the same pace to add a new block and to recreate by the stranger then he
  will never reach to the actual block list"
- Assessment: correct, and the stranger is in fact slower than that. Subskill 6 raised from 1/5
  to 2/5; overall 13/35.
- Asked which of two valid histories to trust. Awaiting answer.

### Consensus, check 7: choosing between two valid histories

- Question: one history has 1,400 blocks and the other 700, and both pass every check.
  Which do you trust, and what does its length tell you?
- Answer: "i guess the 1400 blocks because it's proof of work that it got bigger"
- Assessment: correct. Level stays 2/5 until it holds up in a harder case.
- Asked whether 10,000 fake machines on one laptop help Alice now. Awaiting answer.

### Consensus and attacks, check 8: fake machines under proof of work

- Question: the network now uses proof of work and trusts the longest chain. Do 10,000
  fake machines on one laptop help Alice get her history accepted?
- Answer: "i guess so.. if she has majority machines her choice wins"
- Assessment: incorrect. This carries over the one-vote-per-machine rule; under proof of
  work, guessing power counts. Levels unchanged.
- Asked how many guesses the fake machines make together. Awaiting answer.

### Consensus and attacks, check 9: splitting one laptop

- Question: a laptop makes 1,000,000 guesses per second and is split into 10,000 fake
  machines. How many guesses do they make together, and does she find blocks any faster?
- Answer: "nope"
- Assessment: correct, but the total and the reason were not stated. Levels unchanged.
- Asked what Alice would actually need instead. Awaiting answer.

## 2026-12-31: session 2, continued

### Consensus and attacks, check 10: what Alice actually needs

- Question: fake machines don't help. What would Alice actually need to get her version of
  history accepted, and why is that so much harder to get?
- Answer: "she will need more compute power than all other computers generating new blocks"
- Assessment: correct; the "why harder" half was not answered. Subskill 6 raised from 2/5
  to 3/5 and subskill 7 from 1/5 to 2/5; overall 15/35.
- Asked whether a majority attacker can take Bob's coins. Awaiting answer.

### Learner question: who makes a block?

- Learner asked: "let's take a couple of steps back. someone is signing a block by being
  the first to give it hash? does he gets something for it? does he gets to decide what's
  written in the block?"
- Explained mining, the block reward and fees, and what a miner can and cannot choose.
  Not an assessment; levels unchanged.
- Asked the "Bob pays Alice 20" question again from the miner's side. Awaiting answer.

### Signatures and attacks, check 1: a forged payment in a mined block

- Question: Alice mines a block containing "Bob pays Alice 20", which Bob knows nothing
  about. What happens when the others receive it, and how can they tell?
- Answer: "currently they cannot and may think he did pay"
- Assessment: incorrect. True for the block rules covered so far, but Bob's signature is
  missing. Levels unchanged.
- Asked for recall of signing from diagnostic 2, then what is missing here. Awaiting answer.

### Signatures and attacks, check 2: what the forged payment lacks

- Question: what did Alice have to do to prove a message is hers, what is missing from
  "Bob pays Alice 20", and why can't Alice add it?
- Answer: "bob needs to sign it with his private key so bobs public key would open this
  message"
- Assessment: correct. Verification with the public key was not prompted. "Open" suggests
  encryption, so clarified it. Subskill 3 raised from 2/5 to 3/5; overall 16/35.
- Asked about copying an old signature onto a new message. Awaiting answer.

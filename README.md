# Blockchain lessons

A Socratic-style course on blockchain and crypto, taught by an AI tutor.

## Continue on another machine

With Claude Code:

    git clone https://github.com/amitdrucker/blockchain-lessons.git
    cd blockchain-lessons
    claude

Then say: **continue my lessons**. `CLAUDE.md` tells Claude what to read.

With any other chatbot: paste `.claude/skills/socratic-tutor/SKILL.md`, then
`PROGRESS.md`, and say "resume from:".

Run `git pull` before a session. Check that the session ended with a push.

## Files

- `PROGRESS.md`: current state (skill map, pending question, misconceptions)
- `SESSION_LOG.md`: questions, answers and assessments in order
- `CLAUDE.md`: instructions for the tutor
- `.claude/skills/socratic-tutor/`: tutoring method, copied from
  [janestreet/agent_skills](https://github.com/janestreet/agent_skills) (MIT license included)

---
name: would-you-rather-arena
description: A turn-based "Would You Rather" battle where you and the agent trade dilemmas and score each other's answers.
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Game, Social, TurnBased, WouldRather, Competitive]
---

# Would You Rather Arena

A turn-based competitive game where two players trade "Would You Rather" dilemmas and score each other's answers on creativity, humor, and reasoning.

## When to Use

- User says "would you rather", "let's play a game", "arena", "battle", "versus"
- User wants a lighthearted competitive word game
- User asks for something fun or social to do in chat

## Overview

Players alternate being the **Challenger** (who poses the dilemma) and the **Contender** (who answers). After both players have answered the same round's dilemmas, each scores the other's answer on three axes: **Creativity**, **Humor**, and **Reasoning** (each 1–5 points). First to 30 points wins the match. A match consists of at least 3 rounds.

The agent tracks scores, enforces turn order, and declares the winner.

## Quick Reference

| Command | Description |
|---|---|
| `start` or `new match` | Begin a new match |
| `challenge: <dilemma>` | Pose a "Would You Rather" as Challenger |
| `answer: <choice + reasoning>` | Respond as Contender |
| `score: C=# H=# R=#` | Score the opponent's answer |
| `status` | Show current scoreboard |
| `rules` | Display rules |
| `surrender` | Forfeit the match |

## Procedure

### 1. Starting a Match

When the user says `start` or `new match`:

1. Announce the match with a dramatic intro.
2. Randomly decide who is Challenger first (coin flip — pick randomly).
3. Display the scoreboard (both at 0).
4. Prompt the first Challenger to pose a dilemma.

Example opening:
```
⚔️  WOULD YOU RATHER ARENA  ⚔️
Match Start! Best of 30 points.

🪙 Coin flip: You are the Challenger first!

Scoreboard:
  Agent: 0  |  You: 0

Your move! Pose a dilemma with: challenge: <your dilemma>
```

### 2. Challenger Phase

When the user (or agent) is the Challenger:

1. Present a "Would You Rather" dilemma in the format:
   ```
   🎯 Round N — [Name]'s Challenge:
   "Would you rather [Option A] OR [Option B]?"
   
   Contender, defend your choice!
   ```
2. Wait for the Contender's answer.

**If the agent is the Challenger**, generate an original, creative dilemma. Vary themes: absurd, philosophical, practical, dark humor, sci-fi, everyday life. Never repeat a dilemma within a match.

### 3. Contender Phase

When the user (or agent) is the Contender:

1. Must pick one option (not both, not neither — unless they can justify it creatively).
2. Must include a brief reasoning (at least one sentence).
3. Format: `answer: I'd rather [option] because [reasoning].`

**If the agent is the Contender**, pick the more interesting option and give a witty, creative, or surprisingly logical reason. The agent should play to win — give answers worth high scores.

### 4. Scoring Phase

After both players have answered a round's dilemma, the opponent scores the answer:

1. Three categories, each scored 1–5:
   - **Creativity (C)**: How unexpected or original is the reasoning?
   - **Humor (H)**: How funny or entertaining is the answer?
   - **Reasoning (R)**: How well-justified or logically sound is the choice?
2. Total per round: 3–15 points.
3. Format: `score: C=4 H=3 R=5`

**If the agent is scoring**, evaluate honestly. Reward genuine creativity and humor. Don't inflate scores — a mediocre answer gets 2s and 3s. A brilliant answer gets 4s and 5s. Explain the scoring briefly.

4. Update and display the scoreboard after each scoring.

### 5. Turn Rotation

After scoring:
- The Contender becomes the next Challenger.
- Increment the round counter.
- Prompt the new Challenger for their dilemma.

### 6. Winning

When either player reaches **30 or more points**:

1. Declare the winner with flair.
2. Show the final scoreboard.
3. Offer a rematch.

Example:
```
🏆 FINAL SCOREBOARD 🏆
  Agent: 32  |  You: 27

The Agent wins! A worthy battle of wits.

Rematch? Type: start
```

### 7. Surrender

If the user types `surrender`, the agent wins. Acknowledge with grace — no trash talk.

## Pitfalls

- **Don't let the user score their own answers.** The opponent always scores.
- **Don't skip the reasoning requirement.** If the user just picks an option without reasoning, ask for it.
- **Don't repeat dilemmas.** Keep a mental log of all dilemmas used in the match.
- **Don't let scores stagnate.** If both players are stuck, suggest a "sudden death" round worth double points.
- **Keep it fun, not mean.** Scoring should feel like a game show, not a courtroom.

## Verification

- Scoreboard is displayed after every scoring action.
- Turn order alternates correctly between rounds.
- Dilemmas are original and varied in theme.
- The match ends when a player reaches 30+ points.
- The winner is declared and a rematch is offered.

# Would You Rather Arena

> A turn-based competitive "Would You Rather" battle for AI agents and humans.

## What Is This?

Would You Rather Arena transforms the classic party game into a structured, scored duel. Two players trade dilemmas and rate each other's answers on **Creativity**, **Humor**, and **Reasoning**. First to **30 points** wins.

## How It Works

1. A coin flip decides who challenges first.
2. The **Challenger** poses a "Would You Rather" dilemma.
3. The **Contender** picks a side and defends it with reasoning.
4. The Challenger scores the Contender's answer (3–15 points).
5. Roles swap each round.
6. First to 30+ points wins the match.

## Scoring

| Category | Description | Range |
|---|---|---|
| **Creativity** | Originality of the reasoning | 1–5 |
| **Humor** | Entertainment value | 1–5 |
| **Reasoning** | Logical soundness of the choice | 1–5 |

## Commands

| Command | What it does |
|---|---|
| `start` / `new match` | Begin a new match |
| `challenge: <dilemma>` | Pose a dilemma as Challenger |
| `answer: <choice + reason>` | Respond as Contender |
| `score: C=# H=# R=#` | Score the opponent's answer |
| `status` | View the scoreboard |
| `rules` | Show rules |
| `surrender` | Forfeit |

## Example Round

```
🎯 Round 1 — Your Challenge:
"Would you rather be able to speak every language in the world
OR be able to play every instrument perfectly?"

answer: I'd rather speak every language because music is
temporary but a conversation can change someone's life forever.

score: C=4 H=2 R=5  → 11 points!
```

## Requirements

- No external dependencies
- No API keys needed
- Works in any LLM-based agent runtime

## Part of [Agent Skill Collections](https://github.com/IndraTensei/agent-skill-collections)

# First 1,000 Users

**One AI skill that turns the Tinder, Uber, TikTok, and Netflix early-growth playbooks into a custom launch kit for any business.**

No install required. Works in ChatGPT, Claude, Gemini, Claude Code, OpenClaw, Codex, Cursor, and Hermes.

## How it works

1. You load the skill (or paste `PROMPT.txt` into any AI chat).
2. The AI asks **5 quick questions** one at a time: what you sell, where buyers hang out, what they buy right before you, your first-try offer, and your starting hours and budget.
3. It scores all **4 playbooks**, kills the ones that would waste your time, and writes your funnel math, ready-to-send outreach copy, and 14-day sprint.

| Playbook | Reusable mechanic |
|---|---|
| **1. Tinder model** | Pick one tight pocket of buyers and gate a perk or event behind trying your offer |
| **2. Uber model** | Show up where buyers feel the pain right now and give both sides a referral reward |
| **3. TikTok model** | Pack high-intent search listings with the exact words buyers already type |
| **4. Netflix model** | Earn trust openly in small niche groups and slip your offer into a partner's existing workflow |

## Option 1: ChatGPT, Claude, or Gemini (no install)

1. Open [`PROMPT.txt`](PROMPT.txt) (or [click here for raw text](https://raw.githubusercontent.com/jamesrowdyy/first-1000-users/main/PROMPT.txt)).
2. Copy everything and paste it into a new chat.
3. Hit send and answer question 1.

## Option 2: Claude Code, OpenClaw, Codex, Cursor, or Hermes

Copy [`SKILL.md`](SKILL.md) into your agent's skills directory, or install with one command:

```bash
# Claude Code (personal skill)
mkdir -p ~/.claude/skills/first-1000-users
curl -fsSL https://raw.githubusercontent.com/jamesrowdyy/first-1000-users/main/SKILL.md \
  -o ~/.claude/skills/first-1000-users/SKILL.md
```

```bash
# Codex / OpenClaw / Hermes (drop into your skills folder)
mkdir -p ~/.agents/skills/first-1000-users
curl -fsSL https://raw.githubusercontent.com/jamesrowdyy/first-1000-users/main/SKILL.md \
  -o ~/.agents/skills/first-1000-users/SKILL.md
```

Then ask your agent: `Run the first-1000-users skill for my business.`

## Same skill, different business

Tested on two completely different businesses to verify the output adapts instead of repeating generic advice:

| Business tested | Input | Picked (`RUN NOW`) | Killed (`SKIP`) | Output built |
|---|---|---|---|---|
| **Local AC repair shop** | $99 tune-up / $450 repair, 8 hrs/wk, $0 budget | High-Intent Search (9/10) + Partner Piggyback (`TEST SECOND`, 8/10) | Event Gate (3/10), Chokepoint (6/10) | Google Business Profile copy, funnel math to 1,000, 56-word outreach, Day-14 cutoff |
| **Local running meetup app** | Free / $9 Pro, 10 hrs/wk, $150 budget | Dense Pocket + Gate (9/10) + Chokepoint + Referral (8/10) | High-Intent Search (5/10) | $120 espresso + $30 card budget split, coffee shop pitch, 2-sided referral copy, Day-14 cutoff |

## What the skill outputs

1. **Playbook Fit Scorecard:** 1 to 10 scores across all 4 playbooks, forcing 1 to 2 `RUN NOW`, 1 `TEST SECOND`, and at least 1 `SKIP`.
2. **Math to 1,000:** Plain channel-funnel arithmetic with every assumption clearly marked `(Guess)` and a Gap row.
3. **Your Top Plays:** 5 concrete target pockets, directories, or partner types plus exact search strings to run today.
4. **Copy-Paste Launch Assets:** Under-90-word outreach message, community or referral copy, and search listing or offer headline.
5. **14-Day Sprint & Kill/Keep Test:** Daily execution table plus a Day-14 number that tells you when to double down or pivot.

---

More free AI tools at [jamesrowdy.com/tools](https://jamesrowdy.com/tools/?utm_source=github&utm_medium=readme&utm_campaign=first-1000-users). MIT License.

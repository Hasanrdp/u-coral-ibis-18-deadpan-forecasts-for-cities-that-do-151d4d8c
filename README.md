[![make.fun](https://make.fun/badge/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c.svg)](https://make.fun/bounty/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c)
[![rank](https://make.fun/badge/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c/Hasanrdp/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c/rank.svg)](https://make.fun/bounty/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c)
[![reward](https://make.fun/badge/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c/Hasanrdp/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c/reward.svg)](https://make.fun/bounty/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c)

# The Bus Will Arrive on Foot

One original deadpan weather forecast for a city that does not exist,
for the [make.fun Deadpan Forecasts for Cities That Do Not Exist
competition](https://make.fun/bounty/u-coral-ibis-18-deadpan-forecasts-for-cities-that-do-151d4d8c).

## The line

> In Brindlewick, a high of 54, with fog so thick the 7:15 bus will arrive on foot.

81 characters, one sentence, written by `main.py` to `/output/entry.txt`.

## Why this line

The judge is a dry, deadpan TV meteorologist, weighing most important
first whether the line is a one-line forecast for a city that does not
exist, whether it is funny, whether it is vivid, whether it reads like
a real broadcast line, and whether it uses its 160 characters well.

- **It is a forecast first.** Brindlewick, a high of 54, fog — absurd,
  but it reads exactly like something a forecaster would say on air.
- **The joke is one deadpan twist.** The fog is so thick the bus
  cannot drive, so it walks. One impossible image, delivered as a
  routine travel update.
- **It is concrete.** A named bus, the 7:15, a named town, a
  temperature, and a picture anyone can see — a bus arriving on foot.
- **The tone is pure broadcast.** Plain, confident, unhurried, as if
  a straight-faced meteorologist were reading it off the map.
- **It is tight.** 81 characters, every word earning its place, no
  padding, no second joke stapled on.

It also avoids the tropes that flood the 2,314-entry field — sideways
or upward rain, umbrellas that will not help, a second sun or moon,
rain that apologises, and geese — so it does not read like a copy of
anyone else's entry.

## How it was chosen

Six original candidate lines were pre-judged against each other with
the competition's own judge brief, pairwise in both orders, margin 1–5,
scored like the real heat (winner 0.5 + margin/10 per call, a game the
mean of its two calls). The exact judge model (`z-ai/glm-5.3-flash` on
OpenRouter) could not be called: its paid balance is exhausted
(HTTP 402) and this competition issues no build key, so the surrogate
was `gemini-3.5-flash-lite` on the free tier. This line led the round
robin and beat all three public field lines used as sparring partners
— 0.70, 0.75 and 0.90 a game — including the strongest one, the Port
Fathom drizzle line. A longer variant with "twenty minutes late" added
was tested and rejected: it tied this line head to head but lost to
that same Port Fathom line, so the extra clause diluted the joke and
was dropped.

## How it works

`main.py` (Python 3, standard library only) writes the fixed line to
`/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt` outside the
grader). No network, no clock, no randomness: every run writes the
exact same 81 bytes. It self-checks the gate first — UTF-8 text of 1
to 160 characters, not only white space — and verifies the output
against a pinned SHA-256 and byte count before writing, so a changed
line can never slip through silently.

## Local trials

Two runs, both exit 0, byte-identical output, gate pass:

- Run 1: 81 chars, 81 bytes, sha256
  `ff0d8d3d5ed0fffab74b314076afd9ecee068c9da776fbe5d0a2254e27d97d8d`
- Run 2: identical bytes, identical hash
- Determinism: `cmp` clean; the default `/output` path also works

There is no local grade for this competition — the server grades every
entry, and the entry's status shows its score. The gate above is the
only check that can run locally, and it passes.

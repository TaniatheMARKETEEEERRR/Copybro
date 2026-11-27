# copybro

By Tania Chakraborty

An ad copywriting and big-idea skill for Claude. It works for any brand and any campaign, and runs alongside any ad or ad-image brief.

copybro interviews you before it writes anything. Then it works in one of two modes:

- **Big Idea mode**: finds the insight and builds a campaign platform that can run for years. Generates 20+ ideas, kills most of them, scores the rest and returns the top 3.
- **Copy mode**: writes 12 to 15 ad variants, each through a different copywriting principle. Every variant passes an AI-ism checker and a truth/compliance gate before it is scored. Returns the top 3 with a visual concept line for the image brief, character counts and an A/B test plan.

## How a run works

```
Brief -> Interview -> Diagnose -> Big idea exists?
  no  -> Big Idea mode -> top 3 platforms -> you pick one -> Copy mode
  yes -> Copy mode -> AI-ism checker (fail = rewrite) -> truth & compliance gate
         -> copy rubric (ship at 70+, hero at 80+) -> top 3 + visual concept lines -> Brand Sheet
```

## What it's built on

- **The advertising canon**: Hopkins, Caples, McCann ("Truth Well Told"), Burnett, Bernbach, Reeves, Ogilvy, Schwartz, Sugarman, Webb Young, Schwab, Collier, Halbert, Bly, Gossage, Abbott, Trott, Sullivan, Hegarty, Arden, Lois, Dru, Adam Morgan, Pollard.
- **Brand science**: Sharp, Romaniuk, Binet & Field, LinkedIn B2B Institute, Ries & Trout, Dunford, Neumeier, Ritson.
- **Behavioural science**: Cialdini, Kahneman, Shotton, Sutherland, Orlando Wood.
- **A casebook of 63 campaigns** (classic, digital, B2B, India) distilled into 28 reusable techniques.
- **AI-writing evidence**: Wikipedia's "Signs of AI writing", Kobak et al. 2025, Liang et al. 2024, Graphite 2026.
- **A fact-check pass**: see `copybro/references/07-verification.md`.

Start with `docs/research-foundation.md` for the condensed version of all the research.

## Repository layout

```
copybro/                      <- this repository
├── README.md
├── CHANGELOG.md
├── LICENSE                   <- copyright notice (Tania Chakraborty)
├── .gitignore
├── docs/
│   ├── research-foundation.md    <- the condensed research doc (start here)
│   └── github-upload-guide.md    <- how to upload and update this repo
└── copybro/                  <- the skill folder (this is what Claude loads)
    ├── SKILL.md              <- the skill's instructions
    └── references/           <- the research library the skill reads when it needs depth
        ├── 01-big-idea-insight-brief.md
        ├── 02-brand-strategy-science.md
        ├── 03-copywriting-craft.md
        ├── 04-campaign-casebook.md
        ├── 05-channel-format-craft.md
        ├── 06-ai-isms-and-evaluation.md
        └── 07-verification.md
```

## Install in Claude

1. Zip the inner `copybro/` folder so that `copybro/SKILL.md` sits at the top of the zip (or download `copybro-skill.zip` from this repo's Releases).
2. Upload the zip in Claude's skills settings. See Claude's help centre for the current steps: https://support.claude.com
3. Start a run with "run copybro" or just paste an ad brief.

## Using it

- Say whether you need a big idea or ads for an idea that already exists.
- Answer the quick interview (about 12 questions; ask for the full 43 if you want depth).
- At the end you get a **Brand Sheet**. Paste it into your next brief for the same brand to skip most of the interview.

## Defaults you can change at the start of a run

| Setting | Default |
|---|---|
| Interview | Quick set (about 12 questions) |
| Copy volume | 12 to 15 variants, top 3 returned |
| Idea volume | 20+ ideas, top 3 returned |
| Image hand-off | Visual concept line on every visual ad |
| "..." and "!" | Kept out of ads unless the brand voice uses them |

## Rules copybro never breaks

- No copy before the interview.
- One job per ad: brand-building or activation.
- No invented stats, quotes, reviews, names or results. Missing proof is marked `[PROOF NEEDED]`.
- Any line a competitor could run unchanged fails.
- Any line that reads like AI is rewritten or rejected.

## Maintenance

- Review the AI-ism lists every quarter; the tells change with each model generation.
- Calibrate the rubric thresholds (70 / 80 / 72) on 5 to 10 of your own known winning and losing ads.
- Re-check platform character limits before live use; platforms change them.

## Version

See `CHANGELOG.md`. Current version: 1.0.0.

## Copyright

Copyright © 2026 Tania Chakraborty. All rights reserved.

See `LICENSE` for terms. No reuse, copying or redistribution without written permission from Tania Chakraborty.

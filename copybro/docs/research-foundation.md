# copybro — Research Foundation

27 Nov 2026 · Tania Chakraborty

**copybro** is a copywriting and campaign-thinking skill for any brand and any campaign. It interviews the person first, then works in one of two modes: **Big Idea mode** (find the insight, build the campaign platform) or **Copy mode** (write many ad variants through different principles, kill AI-sounding lines, score and pick the best). This doc condenses six deep research streams (about 36,000 words, 400+ sources) into the rules the skill runs on. The full research files are in `copybro/references/`.

Status: research done, fact-checked, skill built (v1.0.0).

## How copybro works

```
Brief arrives -> Interview (quick set of 12, full 43) -> Diagnose (job, awareness, buying moment)
      |
      v
  Idea exists?
   |-- no:  BIG IDEA MODE
   |        Insight and strategy chain (problem, insight, advantage, brief)
   |        -> Generate 20+ ideas (3+ ideation moves, 28 techniques)
   |        -> Kill filters, then big idea rubric (gates first; 72+ advances)
   |        -> Top 3 platforms to the human (scores and reasons)
   |        -> chosen idea moves on to Copy mode
   |
   '-- yes: COPY MODE
            Write 12 to 15 variants (each through a different lens)
            -> AI-ism checker (words, structure, then judgement)  -- fail: rewrite --> back to writing
            -> Truth and compliance gate (no invented claims, quotes or stats)
            -> Copy rubric (ship at 70+, hero line at 80+)
            -> Top 3 lines + visual concept line (ready for the image brief and A/B test)
```

copybro asks whether a big idea already exists. If not, it finds one first and hands the chosen idea to Copy mode. Every line then goes through the AI-ism checker, which loops back to a rewrite on failure, and through the truth gate before it can be scored.

## The interview: what copybro asks first

No copy or idea gets written until the business problem, the audience, an insight candidate and the proof are on the table. copybro asks a few questions at a time, skips anything already in the brief, and uses the **quick set** (bold) when the person wants speed. If something stays unanswered, it states its assumption and carries on.

| Group | Questions (bold = quick set) | Why it matters |
| --- | --- | --- |
| 0. Mode | **Are we finding the big idea for a campaign, or writing ads for an idea that already exists?** | Picks Big Idea mode or Copy mode |
| A. Business problem | **What problem are we solving, and what happens if we do nothing?** **What does success look like, in numbers, by when?** New buyers, lapsed buyers or more from existing ones? Why now? | One problem only (Pollard, Binet & Carter) |
| B. Audience | **Who exactly is this for? Describe one real person.** What do they think, feel and do today? What should they think, feel and do after? What stops them buying? When does the need get triggered? | From → To shift; category entry points |
| C. Insight | **What do customers admit that they'd never put in a survey?** What odd thing do they do that everyone treats as normal? What two wants pull against each other? | Insight = unspoken truth with a tension |
| D. Competition | **Who are the main competitors, and what does each claim?** What does every brand in the category say and show? Which convention could we break? | Swap test; Dru's disruption |
| E. Brand | **What does the brand stand for in one sentence, and what would it never do?** Three words it is, three it isn't. Which distinctive assets do we own? Leader or challenger? | Voice, distinctiveness |
| F. Proof | **If people remember one thing, what should it be?** **What proof do we have today?** Is there a weakness we can turn into a strength? | Single-minded proposition; reasons to believe |
| G. Mandatories | **What must appear (logo, legal, offer, CTA)?** What claims can't we make? Words or topics off-limits? | Compliance gate |
| H. Channel | **Where will it run, in which formats?** One-off, campaign or long-term platform? Any PR or partner angle? | Specs and copy length |
| I. Measurement | **Which metric decides if this worked?** What worked or flopped before? Who signs off, and what will they object to? | Scoring and testing |

The full bank (43 questions) is in `copybro/references/01-big-idea-insight-brief.md`.

## Big Idea mode: from insight to campaign platform

A big idea is rare: Ogilvy reckoned under 1 in 100 campaigns has one. copybro treats it that way. It generates volume, then throws most of it away.

**What counts as a big idea.** It spreads **long** (runs for years), **wide** (works in every channel) and **far** (rests on a universal truth) (Alex Murrell). It generates more ideas: if you can't write 10 executions fast, it's an execution, not an idea (Luke Sullivan). It fits in one sentence (George Lois). It rests on a truth (Hegarty: memorable, motivating, truthful).

**Three layers copybro keeps separate**

| Layer | What it is | Example |
| --- | --- | --- |
| Insight | The human truth, with a tension | People only think about milk when it's gone |
| Idea / platform | The thought you can make a thousand things from | Show the food, not the milk (deprivation) |
| Execution | One ad or post | A man with a mouthful of peanut butter who can't answer a radio quiz |

**Insight test.** Fact → observation → insight. A fact describes; an observation describes behaviour; an insight explains the hidden *why* and the tension behind it. Say it out loud: polite nods mean it's a fact; a brief uncomfortable silence means it's an insight (Mark Pollard).

**The strategy chain (run in order)**

1. Diagnose: where are we, why are we there, where could we be? (Stephen King, JWT)
2. Problem in one sentence, in the customer's voice (Pollard)
3. Insight in one sentence with a tension
4. Advantage: real proof only
5. Strategy in one sentence that fails the competitor-swap test
6. One-line brief: Get [who] To [do/think] By [idea] (BBDO tradition) + one single-minded proposition (no "and")
7. List 5 to 10 category conventions before ideating (Jean-Marie Dru)

**Ideation moves copybro runs (at least 3 per brief, 20+ ideas)**

- Convention flip: break one thing everyone in the category does (Dru; Hegarty's "zag")
- Weakness into virtue: Avis No.2, Guinness's slow pour, Marmite's love-it-or-hate-it
- Dramatise or exaggerate a real truth (Paul Arden): Snickers' hunger turning you into someone else
- Deprivation: life without the product (Got Milk?)
- Opposite of the good idea, and design for the extremes (Rory Sutherland)
- Steal from another category: how would a game, a religion or a sports team solve this?
- Make it a product, not an ad: a tool, algorithm or stunt (Snickers Hungerithm)
- Media hack: a cheap adjacency or a rival's assets (Whopper Detour, Compare the Meerkat)
- Provocation and random entry (Edward de Bono), SCAMPER (Osborn/Eberle)
- Webb Young's process underneath it all: gather, digest, incubate, illuminate, shape

**Kill filters**

- Hard gates (fail one, it's dead): on-strategy, true, ownable (fails the swap test), brand-linked, legal and safe
- Kill signals: needs explaining; built on a trend not a truth; a pun with no insight; two propositions fighting; works in one ad only; talks to everyone and no one
- Platform test: 10 executions across 4 channels in 10 minutes, plus the version 5 years out, plus the version a customer would make up. If it stalls, label it a one-off stunt

## Copy mode: the craft spine

Ten rules run through every master copywriter. copybro checks every line against them.

1. Desire comes first. Copy channels desire that already exists; it can't create it (Schwartz, Halbert).
2. Start where the reader is: join the conversation already in their head (Collier) and pitch to their awareness level (Schwartz).
3. The headline does most of the work: it picks the reader and promises a reward (Schwab, Hopkins, Ogilvy, Caples).
4. Be specific: numbers, names and details make claims believable (Hopkins, Caples, Harry Dry).
5. One reader, one idea, one action (Hopkins, Ogilvy, Halbert).
6. Prove it. The more sceptical the market, the more proof it needs (Schwab, Bird, Schwartz).
7. Write like a person talking; read it aloud (Halbert, Brignull, Abbott).
8. Never be boring: people read what interests them, and sometimes that's an ad (Gossage, Ogilvy).
9. Say only what you can own: if a competitor could sign the line, it fails (Harry Dry).
10. Write many, choose few, then test (Sullivan's 100 lines; Caples, Hopkins).

**Formula picked by the reader's awareness (Schwartz × formula)**

| Reader is… | Lead with | Formula |
| --- | --- | --- |
| Unaware | A story or identity they recognise | BAB, story lead |
| Problem aware | The pain, named exactly | PAS |
| Solution aware | Why this way beats other ways | QUEST, 4Ps |
| Product aware | Proof and mechanism | FAB, AAPPA |
| Most aware | The offer: price, deadline, push | Offer-first |

**Headline families copybro draws from** (36 templates in `03-copywriting-craft.md`): how-to, why, which, who-else, because, if-you, advice-to, testimonial, self-test, warning, addressed-to, question, facts-and-figures, introducing/announcing/new/now/at-last, price and offer, one-to-three words, command, reason-why, curiosity (always paired with a benefit), problem-aware, identity, named mechanism.

**Tagline rules**: ownable; tied to the big idea; short; rhythm and sound help (rhyming lines are judged more believable, McGlone & Tofighbakhsh 2000); a clear self-interest; won't date; checked for trademark clashes; a person would say it out loud.

## Brand strategy and buyer psychology

copybro diagnoses before it writes (Mark Ritson): category, competitors, the brand's rank, the buyer, and what the brand is already known for. Then it picks 2 to 3 attributes at most to stand for, and the one job of this piece.

**Positioning tools by situation**

- Leader / challenger / flanker / guerrilla posture by market rank (Ries & Trout, *Marketing Warfare*)
- B2B tech positioning in five parts: competitive alternatives, unique attributes, value, best-fit customers, market category (April Dunford, *Obviously Awesome*)
- Onlyness statement: "our brand is the only ___ that ___" (Marty Neumeier, *Zag*)
- Distinctiveness over differentiation; reach light buyers; build mental and physical availability (Byron Sharp, *How Brands Grow*; Jenni Romaniuk on distinctive assets and category entry points)

**Brand-building vs activation: never one ad for both jobs** (Binet & Field)

|  | Brand-building | Activation |
| --- | --- | --- |
| Talks to | Everyone in the category, incl. the 95% not buying now | People about to buy |
| Message | One emotional idea + brand cues | Offer, price, proof, urgency |
| Shape | Story: character, incident, place (Orlando Wood) | Direct "you, now", one clear CTA |
| Branding | Distinctive assets throughout | Clear brand + one CTA |
| Lasts | Years, same idea repeated | Days to weeks, refreshed often |
| Mix | about 60:40 brand:activation in B2C | about 46:54 in B2B, roughly 50:50 (B2B Institute, findings called tentative) |

**B2B rules**: only about 5% of buyers are in-market at once (John Dawes, a heuristic); brand early and keep it on screen; use human characters and emotion; write to buying situations ("when the board asks for…"); make the safe choice feel safe for the whole buying committee; avoid walls of features ("product delusion", Peter Weinberg).

**Psychology, used on purpose (1 to 3 per ad, never scattered).** `02-brand-strategy-science.md` maps 32 biases to copy techniques. The most useful in ads:

| Bias (source) | Copy move |
| --- | --- |
| Social proof (Cialdini, Shotton) | Real numbers of people "like you"; never "most people fail to…" |
| Pratfall effect (Shotton) | Admit a small real flaw that implies a bigger strength |
| Concreteness and precision (Shotton) | Scenes people can picture; specific true numbers over round ones |
| Loss framing (Kahneman) | The cost of doing nothing; best for activation |
| Rhyme-as-reason (McGlone & Tofighbakhsh) | Rhyme or near-rhyme a tagline |
| Labelling (Shotton) | A noun identity: "be a member", not "subscribe" |
| Authority, scarcity, reciprocity (Cialdini) | Real credentials; real limits with a reason; give first, then ask |
| Anchoring and price relativity (Kahneman, Ariely) | Show a higher reference first; middle option as best value |
| Distinctiveness (Von Restorff, Romaniuk) | Break the category's look and language; repeat owned assets |
| Ease (Shotton) | Remove one step and say so: "Live in a day. No IT ticket." |

## Technique library from 63 great campaigns

The casebook (`04-campaign-casebook.md`) covers 63 campaigns: classic print, long-running platforms, the digital era, B2B/SaaS and India. Each is broken down into problem, insight, idea, execution, sourced result and technique. These are the 28 reusable techniques copybro can pull from.

| Technique | How to use it | Proven by |
| --- | --- | --- |
| Flip the flaw | Name the obvious weakness, show what good thing it proves | VW Think Small, Guinness, Burger King Moldy Whopper |
| Underdog | "Because we're No.2 / smaller / newer, we do X harder" | Avis, Salesforce, Apple 1984 |
| Name the enemy | One villain that isn't the customer | Salesforce "No Software", HubSpot vs outbound, Dove vs beauty norms |
| Product truth dramatised | The oddest true detail, staged vividly | Rolls-Royce clock, Volvo Epic Split |
| Demonstration as spectacle | Prove it live, ideally something "impossible" | Volvo Live Tests, Fevicol bus, Shot on iPhone |
| Absurd exaggeration | "It's so ___ that ___" | Old Spice, FedEx, Snickers |
| Human truth platform | "When people ___, they always ___" | Snickers hunger, Specsavers, Priceless |
| Deprivation | Life without the product | Got Milk? |
| Distinctive asset as the idea | A colour, shape, character or sound becomes the campaign | Absolut bottle, Economist red, Intel bong |
| Remove the logo | Show a fragment; the audience completes the brand | McDonald's Raise Your Arches, Heinz Draw Ketchup |
| Fixed format | A template refilled for years | Priceless, Absolut ___, Amul topicals |
| Topicality | React to culture fast inside a fixed frame | Amul, Duolingo, Zomato |
| Data as creative | First-party data as the headline | Spotify Wrapped and billboards |
| Social experiment | Prove the insight on camera | Dove Sketches, #LikeAGirl |
| Reclaim the word | Invert a phrase used against your audience | #LikeAGirl, Surf Excel "Daag achhe hain" |
| Own a phrase | A line people say in daily life | "Simples", "Should've gone to Specsavers" |
| Brand character | A persona that carries stories and social | Meerkats, Duo the owl, ZooZoos, Amul girl |
| Participation | The audience completes the ad | Share a Coke, Spotify Wrapped |
| Competitor jiu-jitsu | Use a rival's assets as your media | Whopper Detour, Zendesk Alternative |
| Stunt / cultural symbol | A physical act the news must cover | Fearless Girl, Patagonia NYT ad |
| Anti-ad | An ad that seems to argue against buying | Patagonia "Don't Buy This Jacket" |
| Crisis candour | Own the failure with humour within 24–72 hours | KFC FCK |
| Self-deprecation | Laugh at the outdated image people hold of you | GE Owen, Mailchimp |
| Literalise a cliché | Take an industry cliché literally | Workday "Rock Star" |
| Name the category | Coin the term buyers will search for | HubSpot "inbound", IBM Smarter Planet |
| Steal a ritual | Attach to an existing cultural moment | Cadbury "Kuch Meetha", John Lewis Christmas |
| Risk reversal (B2B) | Make the safe choice visible to the signer | IBM "nobody got fired", Intel Inside, FedEx |
| Casting against type | A known face in the opposite role | CRED with Rahul Dravid, Snickers with Betty White |

**Quick pick by brief**: product has a weakness → flip the flaw, anti-ad. Challenger → underdog, enemy, jiu-jitsu. Commodity → human truth platform, character, exaggeration. Need to prove quality → truth dramatised, demonstration. "Boring" B2B product → literalise a cliché, self-deprecation, name the category. Low budget, need fame → stunt, topicality, casting against type. Service failure → crisis candour.

**Cross-cutting lessons**: the insight is usually an uncomfortable truth; one idea, many executions; proof beats claims; distinctiveness can be tested by hiding the logo; an enemy sharpens everything; B2B rewards the brave; award-entry results are often self-reported, so judge the mechanism, never invent figures, and flag ethical risk (Marlboro, De Beers and IBM's fear selling are in the casebook with warnings).

## Channel rules: how copy changes by placement

`05-channel-format-craft.md` has a full spec table (every field, recommended and max lengths, source, checked 27 Nov 2026). copybro re-checks limits before live use because platforms change them.

**Copy by objective**

| Objective | Copy's job | Moves | Measure |
| --- | --- | --- | --- |
| Awareness (the 95%) | Link the brand to future buying moments | One emotional idea, brand early, soft or no CTA | Reach, recall, brand lift |
| Consideration | Show fit, cut risk | How it works, proof, comparison with the status quo | Engaged views, CTR |
| Conversion (the 5%) | Action now | Exact offer, keyword in headline, one CTA, friction removers, deadline | CVR, CPA |
| Retargeting | Answer the objection that stopped them | Objection handling, social proof, offer; rotate creative often | CVR |
| B2B buying group | Build consensus | Shared group outcome first, then role versions (CFO: ROI; user: workflow; IT: security) | Deal quality |

**Placement rules in brief**

- **LinkedIn**: about 150 characters of intro text show before "see more"; headline about 70 recommended. 4 to 5 ads per campaign.
- **Meta**: about 125 characters of primary text before "more"; headline about 40. Keep text out of the top 14% and bottom 35% of 9:16 placements. A few conceptually different ads beat many cosmetic variants.
- **Google RSA**: up to 15 headlines of 30 characters, 4 descriptions of 90. Each headline must make sense alone and in any combination.
- **YouTube** (Google ABCD): Attract in the first seconds, Brand early and often, Connect with emotion, Direct with a clear CTA.
- **TikTok**: native style, hook in the first second, captions always.
- **Reddit (2026 study of about 150,000 ads)**: overlay text cut image conversion about 13% unless it signalled urgency; captions lifted video about 8%; a logo lifted conversion 108%.
- **Billboards / OOH**: about 7 words or fewer. **Radio**: write for the ear, repeat the brand. **Email**: subject + preheader work as one line. **Landing pages**: match the ad's promise word for word.

**Copy + image (for ad-image briefs)**

- 1 + 1 = 3: the picture and the headline must not say the same thing (DDB, Helmut Krone).
- One focal point, one message, one CTA. On statics, keep overlay to about 3 to 6 words; the headline lives in the platform text field.
- Contrast at least 4.5:1 for normal text and 3:1 for large text (WCAG), alt text on every image, brand visible.
- copybro hands the image team a **visual concept line**: what the viewer sees, focal point and crop, how the image and headline differ, on-image text (6 words max, inside safe zones), brand cue, mood/casting/don'ts, alt text.

**Compliance gate**

- Every objective claim ("#1", "fastest", savings, numbers) needs evidence before it runs (FTC in the US, CAP Code in the UK, ASCI in India).
- Unqualified "best" / "No.1" is read as a claim against all competitors.
- Comparisons must be fair and verifiable.
- Never invent customer quotes, names, reviews or stats: the FTC's 2024 rule bans fake and AI-generated reviews. copybro uses flagged placeholders instead.
- Disclose paid endorsements, and label AI-made people and scenes where rules require it (ASCI, Sep 2026).

## The AI-ism checker

Every variant passes through three checks before it can be scored: a word and phrase scan, a structure and rhythm scan, then a judgement pass ("Would a sharp human copywriter at a good agency have written this exact line?"). A failed line is rewritten by adding a specific from the brief, never by swapping in a synonym ("unlock" → "unleash" doesn't count), and the check runs again.

**What the evidence says**

- The strongest current tell is "It's not X, it's Y" / "not just X, but Y" (about 6% of ChatGPT messages in a Washington Post dataset).
- Vocabulary surges are documented: "delves" about 28× more common in post-ChatGPT abstracts (Kobak et al., 2025); "meticulous" about 35× in peer reviews (Liang et al., 2024).
- Tells drift by model: newer models use far fewer em dashes (Graphite, 2026; figures not independently verified), so em dashes are now a weak signal.
- Single tells prove nothing; clusters do (Wikipedia "Signs of AI writing"). The checker is a quality gate, not a test of who wrote it.

**Severity levels**

| Level | Meaning | Action |
| --- | --- | --- |
| S1 hard reject | The best-known tells | One hit kills the variant; rewrite from scratch |
| S2 strong | Common in AI text, rare in good ad copy | One hit: rewrite the line. Two or more: reject |
| S3 weak | Humans do it often too | Only counts in clusters (3+ per 100 words) |
| S4 context | Fine in some formats | Checked against the format whitelist |

**S1, hard reject**: unlock, unleash, elevate, supercharge, game-changer, synergy, tapestry, ever-evolving; "in today's fast-paced / digital world"; "say goodbye to…"; "designed for the way you work"; "take your X to the next level"; "unlock the power of"; "stands as a testament"; "No X. No Y. Just Z."; "let that sink in"; "that's it, that's the post"; a straw-man "It's not X, it's Y"; any headline a competitor could run unchanged; any invented specific.

**S2, strong (sample)**: delve, testament, underscore, showcase, pivotal, seamless, effortless, empower, revolutionize, transform, next-level, cutting-edge, leverage, harness, holistic, innovative, world-class, best-in-class, reimagined, journey (figurative), landscape (figurative), navigate (figurative), "imagine a world", "picture this", "whether you're X or Y", "meet [product]", "here's the thing", "the result?", "the best part?", "more than just", "you're not alone", "at the end of the day", "experts agree", "studies show", tidy "-ing" tails, "serves as" instead of "is", emoji bullets.

**S3, weak (clusters only)**: crucial, robust, comprehensive, streamline, optimize, curated, tailored, dynamic, powerful, intuitive, solutions, em dashes, uniform sentence length, colon reveals, repeated openings.

**Content-level tells the model must judge**: no specifics; generic benefits; inflated significance; vague attribution; hedging; a claim that could belong to anyone.

**When not to reject (false-positive rules)**

- Antithesis, short fragments and triads are real headline craft: allowed once per set when concrete.
- Honour a captured brand voice (for example "…" and "!" in LinkedIn founder-voice posts); the content-level rules still apply.
- Category words buyers literally search for, quotes, product names and titles are exempt.
- Some vocabulary (e.g. "delve") is normal in some Englishes.

The list should be reviewed every quarter because the tells change with each model generation.

## Scoring rubrics

Both rubrics use pass/fail gates first, so a clever line that fails the AI-ism check or the truth check can't win on points. The scorer writes its reason before each score (this cuts halo effects). Scores are a screening tool, not a sales prediction; live A/B tests decide. The weights draw on System1 (emotion, fast branding), Kantar (meaningful, different, branded), Nielsen (creative drives about half of an ad's sales effect) and Trott (impact → communication → persuasion).

**Copy rubric (headlines and ad copy)**

Gates: AI-ism check passes · every claim traceable to the brief · within legal/brand rules · fails the competitor-swap test.

| Criterion | Weight | Scores 5 when… |
| --- | --- | --- |
| Impact / stopping power | 20 | Surprising or tense from the first words |
| Single-minded clarity | 15 | One message, understood in about 2 seconds |
| Specificity | 15 | A picture forms: a number, name or sensory detail |
| Distinctiveness | 15 | Only this brand could say it |
| Customer relevance | 15 | Hits a real pain or desire from the interview |
| Emotional pull | 10 | A positive, intense feeling (delight, surprise, recognition) |
| Brand linkage | 5 | The brand is integral to the line or its payoff |
| Format fit and voice | 5 | Fits the placement and sounds like the brand |

Ship at 70+. A hero line needs 80+ with nothing below 3. Ties go to distinctiveness, then specificity.

**Big idea rubric**

Gates: says itself in one sentence of 15 words or fewer · built from a stated insight, not a feature · passes the swap and cover-the-logo tests · its wording passes the AI-ism check.

| Criterion | Weight | Scores 5 when… |
| --- | --- | --- |
| Insight strength | 20 | A non-obvious human truth that makes people nod |
| Strategic fit | 15 | Clearly drives the objective and the behaviour change |
| Surprise (Ogilvy's "gasp") | 15 | You wish you'd thought of it |
| Ownability | 15 | Only this brand can credibly own it |
| Campaignability | 15 | Endless executions across channels and years |
| Emotional potential | 10 | Strong positive emotional territory |
| Simplicity | 5 | Graspable instantly |
| Proof-ability | 5 | The brand has evidence that makes it believable |

Advance at 72+, with insight and ownability both at 4 or more. copybro presents the top 2 to 3 ideas with each score and a one-line reason, and the human decides.

Thresholds are a starting point: they should be tuned on 5 to 10 of the brand's known winners and losers.

## Verification

A separate agent that hadn't seen the research being written fact-checked it: the priority unverified items, 17 random numeric claims (13 matched, 2 corrected, 1 tightened, 2 not confirmable), and contradictions between files. Corrections are applied to the research files. Full table with source URLs: `copybro/references/07-verification.md`.

| Claim | Status | What stands now |
| --- | --- | --- |
| Ogilvy's five big-idea questions | Verified | Fifth question reads "Could it be used for 30 years?" |
| Harry Dry's three rules; Hormozi's value equation | Verified | As written |
| Caples: self-interest > news > curiosity | Verified | As written |
| Google ABCD lift (+30% short-term, +17% long-term) | Verified | Google's claim, validated with Kantar |
| Effie weights 23.3 / 23.3 / 23.3 / 30 | Verified | Results weigh most |
| Cannes Creative Effectiveness weights | Verified | 25 idea / 25 strategy / 50 results |
| Peter Field's ~11× efficiency for awarded work | Verified | As written |
| Loss aversion about 2× (Kahneman) | Verified | Estimated λ = 2.25 |
| Nike "Just Do It" | Verified | Share 18% → 43%; sales $877M → $9.2B |
| Trott: 4% remembered well, 7% badly, 89% not at all | Attributed | His own claim (Zee Melt 2019); no study named |
| B2B brand:activation split | Corrected | About 46:54 in the primary report (roughly 50:50) |
| Whopper Detour ROI | Corrected | 27:1 (the $37M was earned media) |
| Clairol "Does she…or doesn't she?" | Corrected | 1956; line coined in 1955 |
| Volvo Epic Split "half of viewers" | Corrected | 40–50% of core-target truck buyers |
| Tagline credits checked (Nike, L'Oréal, BMW, FedEx, Heineken) | Verified | As written |
| Aldi +30%; *Effectiveness in Context* 62:38 | Not confirmed | Not used in copybro until sourced |
| Fearless Girl, Meerkat and Dumb Ways to Die figures; Graphite em-dash figures; 2–7 word tagline length | Still unverified | Kept as "reported"; copybro never quotes them as fact |

**Contradictions resolved for the build**

- One scorer: the weighted 0–100 rubric above is the single score; the other files' checklists become sub-checks that feed it. Ship at 70, hero line at 80.
- Em dashes: a weak tell only; never reject on dashes alone.
- ABCD figures: treated as verified.

## Decisions taken for v1.0.0 (defaults, changeable per run)

| Decision | Default in the skill |
| --- | --- |
| Brand memory | A Brand Sheet at the end of every run, to paste into the next brief for the same brand |
| Image hand-off | A visual concept line on every visual ad |
| Volume | Copy mode: 12–15 variants → top 3. Big Idea mode: 20+ ideas → top 3 |
| "…" and "!" | Kept out of ads unless the captured brand voice uses them |
| Interview length | Quick set (about 12 questions); full 43 on request or for a new big idea |

---

Copyright © 2026 Tania Chakraborty. All rights reserved.

# 06 — AI-isms detector spec + how ads are judged

Research stream for **copybro** (brand-agnostic copy skill). Part A is the spec for the AI-ism checker that rejects copy. Part B covers the evaluation frameworks and gives two scoring rubrics.

**Evidence status.** Claims marked **[verified]** were read in a source during this session. Claims marked **[unverified]** come from widely repeated industry knowledge, because the session's web-search budget ran out partway through Part B. Check those before quoting them to a client. I could not fetch Wikipedia's "Signs of AI writing" page directly (URL not found from this environment). Part A uses the blader/humanizer skill, which paraphrases that page, plus primary studies.

---

## PART A — AI-ism detector spec

### A1. What the evidence says (the basis for the rules)

| Finding | Source | What it means for copybro |
|---|---|---|
| In 15M+ PubMed abstracts, LLMs caused an abrupt rise in "style words". At least 13.5% of 2024 abstracts were LLM-processed. "delves" ran at 28x its expected frequency, "underscores" 13.8x, "showcasing" 10.7x. Of the 2024 excess style words, 66% were verbs and 14% adjectives. [verified] | Kobak et al., *Science Advances* 2025 | Fancy verbs are the biggest single vocabulary tell, more than nouns. |
| In ICLR 2024 peer reviews, "commendable", "meticulous" and "intricate" became 9.8x, 34.7x and 11.2x more likely to appear in a sentence. [verified] | Liang et al., ICML 2024 | Evaluative praise adjectives are a tell. |
| Phrase multipliers versus human text: "as a poignant" 49,000x, "serves as a powerful" 10,000x, "serves as a testament" 4,000x, "vibrant tapestry" 17,000x, "In the ever-evolving" 11,000x, "important to note" 3,000x. [verified] | Pangram Labs blog | Multi-word stock phrases are far more diagnostic than single words. |
| Variations of "not just X, but Y" appeared in about 6% of all July ChatGPT messages in a 328,744-message dataset. The Post cautioned that traits raise probability but don't prove authorship. [verified via Decrypt] | Washington Post analysis | Negative parallelism is the #1 structural tell. |
| Pangram says "not just X, but Y" occurs about 3x more often in AI text than in human text. Barron's counted the construction in Fortune 500 filings rising from about 50 in 2023 to over 200 in 2025. [verified via TechCrunch / secondary coverage] | Pangram; Barron's | Corporate and marketing copy is already infected, so human-written brand copy can carry it too. |
| Graphite's 2026 model tells (reported by Inc.): "this matters" 116x, "why __ matters" 92x, "is more than a __, it" 98x, "less like a _ and more like" ~105x, "looking ahead the" 40x, "adds another layer" 27x, "what comes next" 24x, "rather than simply" 32x. Words: "dependable" 23x, "clearer" 14x, "matters" 13x, "quietly/practical/steady" 11x. Newer Claude and GPT models use em dashes 95–99% less than earlier versions. 65% of tells are unique to one model family. [verified via Inc.] | Graphite (via Inc., 2026) | The tell set shifts with each model. Em dashes are now a weak signal. "Matters", "quietly" and contrast framings are the current tells. The list needs refreshing. |
| GPTZero's 10 named patterns: Overblown Importance, Name Dropping, Empty Commentary, Sales-pitch Tone, Phantom Experts, Dressed-up Verbs, "Not just X, but Y", Everything in Threes, Unnecessary Caveats, Chatbot Language. [verified] | GPTZero | These are the content-level tells that a word list misses. |
| AI fiction overuses quiet, hum, echo, ghosts, whispers and liminal. [verified] | Sam Kriss, NYT Magazine (via Max Read) | Sensory "quiet" vocabulary is a tell in brand storytelling and manifesto copy. |
| A self-published analysis of 500 AI LinkedIn posts found 91% used one sentence per line. 82% opened with one of three templates (contrarian hook, humble-brag confession, single-line shock). "Here's the thing" appeared in 34% of posts. The author calls the results "directional". [verified, low rigor] | dev.to (A. Vega) | Use for LinkedIn/social rules, but weight it lightly. |
| Originality.ai finds that the most frequent ChatGPT words are ordinary ("which", "such", "create"), and argues humans can't classify AI text from word lists alone. [verified] | Originality.ai | Frequent ≠ diagnostic. Only over-represented items count. |
| A writer ran a checklist of popular tells against celebrated novelists: it flagged Ishiguro 24/30 samples and Morrison 34/45. [verified, LinkedIn post, anecdotal] | W. Bryant | False positives are real. Never reject on one weak tell. |
| Nigerian English uses "delve" as normal formal vocabulary. One theory links its LLM frequency to annotation labor there. [verified] | Paul Graham "delve" controversy; Guardian via Simon Willison | Vocabulary tells are dialect-sensitive. |

**Design principle.** Detection is cumulative. Hard tells reject on their own. Weak tells count only in clusters. Copybro's job is not to beat a detector. The goal is copy a reader can't tell from a sharp human writer's, and the fix for nearly every tell is the same: **replace the gesture with a specific**.

### A2. Severity scale

| Level | Name | Meaning | Action |
|---|---|---|---|
| **S1** | Hard reject | Unambiguous machine residue or the most-recognised tells | One hit rejects the variant. Rewrite from scratch, don't patch. |
| **S2** | Strong | Highly over-represented in AI text and rare in good human ad copy | 1 hit = flag and rewrite the line. 2+ hits in one piece = reject. |
| **S3** | Weak | Humans do this often too | Counts only in clusters: 3+ distinct S3 hits per 100 words = reject. |
| **S4** | Context | Fine in some formats and banned in others (e.g. fragments in a headline) | Check against the format whitelist (A9). |

**Scoring formula:** `AIscore = 10×S1 + 3×S2 + 1×S3`, normalised per 100 words for body copy and counted raw for headlines and taglines. Reject if any S1 hit, or AIscore ≥ 6 for a headline/tagline, or ≥ 8 per 100 words for body copy. Thresholds are a starting proposal, so tune them on the team's own approved copy.

### A3. Banned words (single tokens)

Match case-insensitively on word boundaries, including inflections: `\b(delv(e|es|ed|ing))\b`. Severity in brackets.

**General LLM vocabulary (from Kobak, Liang, Pangram, Pew, humanizer):**
delve [S2], tapestry [S1 when figurative], testament [S2], underscore(s) [S2], showcase/showcasing [S2], pivotal [S2], meticulous(ly) [S2], intricate/intricacies [S2], commendable [S2], interplay [S2], realm [S2], embark [S2], bustling [S2], vibrant [S2], nestled [S2], enduring [S3], garner [S2], bolster(ed) [S2], foster [S2], navigate (figurative) [S2], landscape (abstract) [S2], crucial [S3], vital [S3], robust (non-technical) [S3], comprehensive [S3], notably [S3], additionally [S3], furthermore [S3], valuable [S3], profound [S3], align with [S3], resonate [S2], poignant [S2], beacon [S2], symphony [S1 figurative], labyrinth [S2], myriad/plethora [S2], ever-evolving [S1], paramount [S2].

**2025–2026 model words (Graphite via Inc., humanizer):**
quietly [S2], quiet (as mood) [S2], genuinely [S2], honestly (as opener) [S2], matters / "this matters" [S2], steady [S3], dependable [S3], practical [S3], clearer [S3], hum/humming, echo, whisper, liminal, ghost(ly) in brand storytelling [S2], load-bearing (figurative) [S2].

**Marketing/ad-specific AI clichés (copywriting style guides, Microcopy Examples, B2B buzzword polls):**
unlock [S1], unleash [S1], elevate [S1], supercharge [S1], seamless(ly) [S2], effortless(ly) [S2], empower(ing) [S2], revolutionize [S2], transform(ative) [S2], game-changer/game-changing [S1], next-level [S2], cutting-edge [S2], state-of-the-art [S2], leverage (verb) [S2], harness [S2], streamline [S3], optimize [S3], synergy [S1], holistic [S2], innovative [S2], groundbreaking [S2], unparalleled [S2], world-class [S2], best-in-class [S2], future-proof [S2], redefine [S2], reimagine(d) [S2], curated [S3], tailored [S3], dynamic [S3], powerful [S3], intuitive [S3], journey (non-literal) [S2], solution(s) as a noun for the product [S3].

**Brand-name exemption.** If a word is part of a product name, quoted customer speech, or a category term the buyer actually uses (e.g. "agent assist", or "seamless" in a regulated spec), whitelist it per brand during the interview.

### A4. Banned phrases

| Phrase family | Example (mine) | Why it's a tell | Human fix | Sev |
|---|---|---|---|---|
| Chatbot residue: "Certainly!", "Great question", "I hope this helps", "Here's a…", "Let me know if…", "As an AI…" | "Certainly! Here are five headlines:" | Wrapper text from a chat interface. Pangram measures "As an AI language model" at 294,000x. | Delete the wrapper. | S1 |
| "In today's fast-paced / digital / ever-evolving world" | "In today's fast-paced world, teams need speed." | Generic scene-setting with no information. | Open on the customer's actual moment: "It's 4:55 and the client wants changes." | S1 |
| "Imagine a world where…", "Picture this:" | "Imagine a world where invoices pay themselves." | Stock visualisation opener. | Show the world with one concrete detail. | S2 |
| "Whether you're X or Y…" | "Whether you're a startup or an enterprise…" | False inclusivity that avoids choosing an audience. | Pick one reader and write to them. | S2 |
| "From X to Y" ranges | "From onboarding to offboarding, we've got you covered." | Fake comprehensiveness. | Name the one thing you do best. | S2 |
| "Say goodbye to X (and hello to Y)" | "Say goodbye to spreadsheets." | Template ad line. | State the new behaviour: "Close the books on day two." | S1 |
| "Meet [product]", "Introducing…", "Your [X], reimagined" | "Your inbox, reimagined." | Launch-template headline that any brand could run. | Say what changed. | S2 |
| "Designed for the way you work / live" | "Built for the way modern teams work." | Unfalsifiable and generic. | Name a real working habit. | S1 |
| "Take your X to the next level" | "Take your marketing to the next level." | Empty promise. | Quantify or picture the level. | S1 |
| "Unlock the power/potential of" | "Unlock the power of your data." | One of the most-cited AI marketing phrases. | Say the output: "See which campaigns made money." | S1 |
| "Here's the thing", "Here's the kicker", "The truth is", "Real talk", "Hard truth" | "Here's the thing: most ads fail." | Staged candor announcing the point instead of making it. Measured on LinkedIn at 34% of posts. | Cut it and start at the point. | S2 |
| "Let that sink in", "Read that again", "Full stop.", "That's it. That's the post." | "We cut churn 40%. Let that sink in." | Asks for a pause instead of adding a fact. | Delete it, or add the consequence. | S1 |
| "And honestly?" / "Honestly?" as a standalone beat | "And honestly? It works." | Performed sincerity. | Delete. | S2 |
| "Spoiler:", "Plot twist:", "The result?", "The best part?" | "The result? Happier customers." | Rhetorical Q&A drumroll. | State the result in the same sentence with a number. | S2 |
| "You're not alone" | "Struggling with churn? You're not alone." | Stock empathy. | Cite a specific shared experience. | S2 |
| "At its core", "At the end of the day", "What really matters", "The real question is" | "At its core, it's about trust." | Dresses an ordinary point up as a hidden truth. | Make the specific claim. | S2 |
| "It's important to note", "It's worth noting" | — | Unneeded caveat (3,000x, Pangram). | Delete. | S2 |
| "serves as / stands as a testament / reminder" | "Our award stands as a testament to our team." | Avoids "is". Measured at 4,000–10,000x. | "We won X for Y." | S1 |
| "plays a crucial/pivotal role", "a pivotal moment", "paving the way", "setting the stage" | — | Inflated significance. | State the fact plainly. | S2 |
| "Let's dive in / dig in / deep dive" | — | Staged run-up. | Start. | S2 |
| "this matters", "why X matters", "what comes next", "looking ahead" | "Here's why speed matters." | 2026 model tells (Graphite, 92–116x). | Show the consequence instead of announcing that it matters. | S2 |
| "more than just a…", "less like X and more like Y", "rather than simply" | "More than just a CRM." | Contrast inflation (98–105x). | Say what it is. | S2 |
| "No fluff. No hype. Just X." | "No fluff. No jargon. Just results." | Recognised as an AI fingerprint in marketing. One playbook caps it at one use per guide. | Show the plainness, don't claim it. | S1 |
| Vague authority: "experts agree", "studies show", "industry leaders trust" | — | Phantom experts. | Name the source, or cut. | S2 |
| Engagement-bait closers: "Agree?", "Thoughts?", "What would you add? 👇" | — | LinkedIn template. | End on the strongest specific, or ask a real, narrow question. | S2 |

### A5. Structural / syntactic patterns

| ID | Pattern | Detection rule (regex-like / heuristic) | Example (mine) | Fix | Sev |
|---|---|---|---|---|---|
| ST1 | **Negative parallelism**: "It's not X, it's Y", "not just X, but Y", "isn't about X, it's about Y", split across two sentences ("It's not a tool. It's a teammate.") | `\b(it'?s|this is|that'?s|isn'?t|aren'?t|wasn'?t)\s+(not\s+)?(just|only|merely|simply|about)?\b.{1,40}[,;.—–-]\s*(it'?s|but|it is|this is)\b` plus `\bnot (just|only|merely)\b.{1,60}\bbut( also)?\b` | "It's not software. It's peace of mind." | State Y directly. Keep a contrast only when X is a belief the reader actually holds, named with evidence. | S1 when the X is a strawman, S2 otherwise. Max 1 per campaign set. |
| ST2 | **Forced triads**: three parallel adjectives, nouns or clauses | Three comma-separated items of the same POS followed by "and": `\b(\w+), (\w+),? and (\w+)\b` with the same suffix or POS. Also three consecutive sentences of equal structure. | "Faster, smarter, and simpler." | Use one strong item, or two. Keep three only when there really are three facts. | S2 (S1 if adjective triad in a headline) |
| ST3 | **Shallow -ing tail**: a clause ending in ", highlighting/ensuring/fostering/showcasing/reflecting…" | `,\s+(highlighting|underscoring|emphasizing|ensuring|reflecting|symbolizing|fostering|showcasing|contributing to|enabling|empowering)\b` | "We added 24/7 support, ensuring peace of mind." | Cut the tail, or make it a concrete consequence. | S2 |
| ST4 | **Copula avoidance**: "serves as", "stands as", "functions as", "boasts", "features" in place of is/has | `\b(serves|stands|functions|acts) as\b`, `\bboasts?\b` | "The app boasts a sleek dashboard." | is / has. | S2 |
| ST5 | **Colon reveal**: setup, colon, punchline | `^[^:]{3,60}:\s+\S` in a headline or short line, especially after "The secret", "The answer", "One word", "The kicker" | "The secret to growth: consistency." | Usually fine in a headline only when the setup holds a specific. Otherwise merge. | S3 (S2 with "secret/kicker/answer") |
| ST6 | **Rhetorical-question drumroll** | `\b(The result|The best part|The catch|The kicker|Why|How)\?\s` followed by an answer | "The best part? It's free." | State it. | S2 |
| ST7 | **Arguing with no one**: "I'm not saying…", "Don't get me wrong", "To be clear", "You might think… but" | Phrase list | "Don't get me wrong, ads work." | Remove the phantom objection. | S2 |
| ST8 | **Hedge stacking / false balance**: "While X is true, Y is also important", "could potentially", "it's possible that" | `\bwhile\b.{1,60},\s.{0,40}\b(also|equally)\b`, double modal `\b(could|may|might) (potentially|possibly|arguably)\b` | "While price matters, value is equally important." | Commit to a position. Ads are claims. | S2 |
| ST9 | **Heading/title restatement**: the first line repeats the headline | Token overlap above 60% between the headline and the first body sentence | — | Start with new information. | S3 |
| ST10 | **Summary closer**: "In short", "In summary", "Ultimately", "Overall", or a final line restating the benefit | Sentence-initial list at the last sentence | "Ultimately, it's about helping you grow." | End on the CTA or the sharpest fact. | S2 |
| ST11 | **Contrarian template opener** (social): "Most people think X. They're wrong." / "Unpopular opinion:" / "Nobody talks about…" | Phrase list in the first 20 words | — | Open with your evidence or story. | S2 |

### A6. Rhythm patterns

| ID | Pattern | Detection | Fix | Sev |
|---|---|---|---|---|
| R1 | **Staccato fragment run**: "Fast. Simple. Done." / "No setup. No code. No stress." | 3+ consecutive sentences of ≤3 words, or the template `No \w+\. No \w+\.` | Allow one fragment pair in a headline if it's the brand's established voice. Otherwise write one sentence with a verb. | S1 for the "No X. No Y. Just Z." form, S2 otherwise |
| R2 | **Uniform sentence length** (low burstiness) | Std-dev of sentence length < 3 words across 5+ sentences | Vary deliberately: one long sentence, one very short. | S3 |
| R3 | **One sentence per line** (LinkedIn broetry) | >70% of lines are single sentences separated by blank lines | Group related sentences into short paragraphs. | S3 (S2 on LinkedIn) |
| R4 | **Dramatic one-line closer** after every paragraph | Paragraph-final sentence ≤6 words in >50% of paragraphs | Keep one at most. | S2 |
| R5 | **Repeated openings** (anaphora by default) | Same first word in 3+ consecutive sentences | Vary, unless the repetition is the device. | S3 |
| R6 | **Hyphenated triplets / compound stacks**: "fast-moving, data-driven, future-ready teams" | 2+ hyphenated compound modifiers in one noun phrase | Replace with one concrete descriptor. | S2 |

### A7. Punctuation and formatting

| ID | Pattern | Detection | Note | Sev |
|---|---|---|---|---|
| P1 | Em/en dash as the universal connector | Count `—|–| - ` per 100 words. Over 1 = flag. | Now a **weak** tell. Graphite reports new models use 95–99% fewer dashes, and many good human writers use them. Don't reject on dashes alone. | S3 |
| P2 | Curly quotes where the system uses straight ones | Unicode check | Very weak. Editors add them automatically. | S4 |
| P3 | Exclamation inflation | 2+ `!` in a headline, or more than 1 per 50 words | Brand voice may allow it (some brands' social voice likes "!" and "…"; respect the interview). | S4 |
| F1 | Emoji bullets / emoji in headings (🚀✨💡✅👇🧵) | Line-initial emoji, or emoji in a heading | Template formatting. | S2 (S4 if the brand's social voice uses emoji) |
| F2 | Bold-label lists: "**Speed:** …" | `^\s*[-*]\s*\*\*[^*]+:\*\*` | Labels that add nothing. | S3 |
| F3 | Title Case On Every Word in headlines | >80% of words capitalised, excluding brand style | Fine if the brand style guide says so. | S4 |
| F4 | Ellipsis drama "…and then everything changed." | `\.\.\.|…` before a reveal | Context. Allowed in some founder voices. | S4 |
| F5 | Hashtag walls, "🧵👇" thread cues | 4+ hashtags or a thread emoji | Social only. | S3 |

### A8. Content-level tells (the ones a regex can't catch, so the model must judge)

| ID | Tell | Test the checker applies | Fix | Sev |
|---|---|---|---|---|
| C1 | **No specifics** | Does the line contain at least one of: a number, a proper noun, a time or place, a sensory detail, or a named customer behaviour? | Add one real specific from the brief. Never invent one. | S2 (S1 if the whole variant has none) |
| C2 | **Swap test failure**: a competitor could run it unchanged | Replace the brand name with the top competitor. Does it still work? (Harry Dry's "nobody else can say this" test.) | Anchor to a proof point only this brand owns. | S1 for headlines/taglines |
| C3 | **Generic benefit** (save time, grow faster, work smarter, peace of mind) | Is the benefit category-generic? | Translate it into the customer's measurable or visible outcome. | S2 |
| C4 | **Inflated significance**: "revolutionising", "a new era", "the future of X" | Is the claim bigger than the evidence in the brief? | Scale the claim to the proof. | S2 |
| C5 | **Unearned emotion / sentiment**: "a newfound sense of purpose", "a poignant reminder" | Is there a story beat that earns the feeling? | Show the moment, drop the label. | S2 |
| C6 | **Vague attribution / name-dropping** | Are sources named and real (from the brief)? | Name or cut. | S2 |
| C7 | **Unfalsifiable claims** ("built for modern teams") | Could a reader check whether it's false? (Harry Dry's falsifiability test.) | Make it testable. | S2 |
| C8 | **Mood vocabulary without imagery** ("quiet confidence", "effortless calm") | Abstract nouns modified by mood adjectives, with no concrete object | Replace with an image. | S2 |
| C9 | **Hedged commitment** | Does the copy actually promise something? | Make the promise or the claim. | S2 |
| C10 | **Fabricated specifics** (invented stats or testimonials) | Is every number and name in the brief? | Delete it. This is a compliance failure, not a style issue. | S1 (blocker) |

### A9. False-positive cautions (do NOT reject for these alone)

1. **Single weak tells.** A lone em dash, a curly quote, passive voice, a hedge, or one triad. Human writers do all of these, and the novelist test shows checklists over-flag literary prose.
2. **Legitimate ad craft that looks like an AI pattern:**
   - Antithesis is a classic headline device ("Think small", "Not for everyone" style lines). Allow ST1 once per set when X is a **real** category belief the brief documents.
   - Short fragments are normal in headlines, taglines, OOH and supers. R1 applies to body copy. In a headline, allow up to two fragments.
   - Triads in a rhythm-driven tagline can work when each item is concrete and different.
3. **Brand voice.** If the interview captures a brand voice that uses "…", "!", emoji or one-line paragraphs, honour it. Downgrade those items to S4 and still enforce the content-level tells.
4. **Category vocabulary.** Words buyers literally search for or say (e.g. "seamless integration" in an RFP keyword list) get whitelisted per brand.
5. **Quotations, product names, titles** are exempt.
6. **Dialect.** Vocabulary like "delve" is normal in some Englishes. For copy aimed at those markets, drop the vocabulary weight and keep the structural rules.
7. **Detectors are probabilistic.** The Post's caution applies: patterns raise probability, they don't prove authorship. The checker is a quality gate, not an authorship test.

### A10. Checker procedure (for the skill)

1. **Pass 1, lexical:** run the A3/A4 lists with regex and tally severities.
2. **Pass 2, structural/rhythm/format:** run the A5–A7 heuristics.
3. **Pass 3, judgment:** the model answers C1–C10 for each variant with a yes/no and the offending span.
4. **Compute AIscore and apply the thresholds.** Output for each variant: verdict (PASS / REWRITE LINE / REJECT), each hit with its span, rule ID and suggested fix.
5. **Rewrite rule:** fix by adding a specific from the brief. Never swap a banned word for a synonym ("unlock" → "unleash" doesn't count), and re-run the checker after every rewrite.
6. **Self-audit question last:** "Would a sharp human copywriter at a good agency have written this exact line?" If the honest answer is no, reject.
7. **Maintenance:** the tell set drifts with each model generation (Graphite found 65% of tells are family-specific). Review the list quarterly.

### A11. Final ban list (copy-paste)

**S1, hard reject:** tapestry (fig.), symphony (fig.), ever-evolving, unlock, unleash, elevate, supercharge, game-changer/changing, synergy, "Certainly!/Great question/I hope this helps/As an AI", "in today's (fast-paced|digital|ever-evolving) world", "say goodbye to", "designed/built for the way you (work|live)", "take your X to the next level", "unlock the power/potential of", "let that sink in", "read that again", "that's it. that's the post.", "full stop.", "serves/stands as a testament", "No X. No Y. Just Z.", strawman "It's not X, it's Y", competitor-swappable headline, fabricated specifics.

**S2, strong:** delve, testament, underscore, showcase, pivotal, meticulous, intricate, commendable, interplay, realm, embark, bustling, vibrant, nestled, garner, bolster, foster, navigate (fig.), landscape (fig.), resonate, poignant, beacon, labyrinth, myriad, plethora, paramount, quietly, genuinely, honestly (opener), "this matters / why X matters", "what comes next", "looking ahead", "more than just", "less like X and more like Y", "rather than simply", seamless, effortless, empower, revolutionize, transform(ative), next-level, cutting-edge, state-of-the-art, leverage, harness, holistic, innovative, groundbreaking, unparalleled, world-class, best-in-class, future-proof, redefine, reimagined, journey (fig.), "imagine a world", "picture this", "whether you're X or Y", "from X to Y", "meet [product]", "your X, reimagined", "here's the thing/kicker", "the truth is", "real talk", "and honestly?", "spoiler:", "plot twist:", "the result?", "the best part?", "you're not alone", "at its core", "at the end of the day", "it's important/worth noting", "plays a pivotal role", "paving the way", "let's dive in", "experts agree", "studies show", "Agree?/Thoughts?", -ing tails, copula avoidance, hedge stacks, staccato runs, emoji bullets, hyphenated stacks.

**S3, weak (clusters only):** crucial, vital, robust, comprehensive, notably, additionally, furthermore, valuable, profound, enduring, streamline, optimize, curated, tailored, dynamic, powerful, intuitive, solutions, steady, dependable, practical, em dashes, bold-label lists, uniform sentence length, one-sentence lines, repeated openings, colon reveals.

---

## PART B — How ads are judged

### B1. Why creative quality is worth scoring at all

- **Nielsen / NCSolutions (2017), ~500 CPG campaigns:** 49% of sales lift from advertising came from creative (47% quality and messaging, 2% context). Reach contributed 22%, targeting 9%, recency 5%, and brand factors the remaining 15%. Project Apollo (2006) had put creative at 65%. Weak creative leaves sales lift dependent on media, and strong creative lifts sales and depends on media less. [verified]
- **System1:** adding Star Rating to media weight raises the predictiveness of growth models (System1 cites 48%) compared with share of voice alone. [verified, vendor claim]
- **IPA / Peter Field, *The Crisis in Creative Effectiveness* (2019), ~600 IPA cases, 1996–2018:** creatively awarded campaigns had become *no more effective than non-awarded ones*. Field blames short-termism and says creative best practice can reverse the decline. [verified] Field's earlier IPA work (*The Link Between Creativity and Effectiveness*, 2010/2011) reported large efficiency advantages for awarded work. The often-quoted multiple is about 11x per point of share of voice. [unverified number] **Lesson for copybro:** score for effectiveness drivers (emotion, distinctiveness, branding, long-term idea), not for what impresses award juries.

### B2. Framework summaries

| Framework | What it measures | Key mechanics | Translate into copybro |
|---|---|---|---|
| **System1 Test Your Ad** [verified] | **Star Rating** (1.0–5.9) predicts long-term brand growth from the *type* of emotion felt. Brackets: 1 Low, 2 Modest, 3 Good, 4 Strong, 5+ Exceptional. **Spike Rating** predicts the 8–10-week sales effect from emotional *intensity* plus how fast the brand is identified (≤1.00 Low through ≥1.33 Exceptional). **Fluency** is the % who correctly name the brand (≤72 Low through ≥95 Exceptional). Digital/OOH add Fast Fluency (brand recognition within 2 s). | Only about 1% of ads reach 5 stars. 97.9% of 5-star ads also have above-average Spike, while 60.3% of above-average-Spike ads score only 1–2 stars. Long-term emotional work also sells short-term, and the reverse doesn't hold. | Score **emotional pull** (positive, intense: happiness, surprise), **brand-in-the-first-seconds**, and **brand linkage**. Don't trade emotion for hard sell. |
| **Kantar LINK / LINK+** [partly verified] | Four core components: Engagement, Associations, Short-Term Sales Impact, Long-Term Brand Equity. Kantar says winning ads are distinctive, emotionally engaging, build "meaningfully different" brand associations, and are unmistakably linked to the brand. | Built on Kantar's Meaningful/Different/Salient brand framework. Tests run from storyboard to finished ad. | Score **meaningful** (meets a real need), **different** (vs category), **salient/branded**. |
| **Ipsos (creative pre-testing)** [unverified details] | Ipsos's approach focuses on attention, brand attribution, and motivation/persuasion. Its reported view is that an ad must be *noticed* and *linked to the brand* before persuasion matters. | — | Order of gates: noticed → branded → motivating. |
| **Dave Trott: Impact → Communication → Persuasion** [unverified, widely cited from *Predatory Thinking* / *One Plus One Equals Three*] | Three sequential jobs. Get noticed (impact), be understood (communication), change minds or behaviour (persuasion). Trott often cites a finding that around 89% of ads are neither noticed nor remembered. | Most ads fail at impact. Persuasion without impact is wasted. | Gate 1 of the headline rubric. A line that wouldn't stop a scroller can't score well. |
| **Ogilvy's five questions for a big idea** [unverified wording, widely quoted from *Ogilvy on Advertising*] | Did it make me gasp when I first saw it? Do I wish I'd thought of it? Is it unique? Does it fit the strategy perfectly? Could it run for 30 years? | — | Directly informs the big-idea rubric. |
| **Harry Dry (Marketing Examples) three tests** [unverified, page fetch failed] | *Can I visualise it?* *Can I falsify it?* *Can nobody else say this?* | — | Visualisable, falsifiable, ownable. Maps to C1/C2/C7 in Part A. |
| **Google ABCD (YouTube)** [unverified] | **A**ttract (hook in the first seconds), **B**rand (early, often, multi-sensory), **C**onnect (emotion, story, humanise), **D**irect (clear CTA). Google/Kantar research associates ABCD-aligned ads with higher short-term sales likelihood and long-term brand contribution (commonly cited as +30% and +17%). | Platform-specific checklist. | Use for video/social scripts. Brand-early also matches System1 Fast Fluency. |
| **Effie** [partly verified] | Four pillars of effectiveness, with a score per pillar. Effie's site says scoring favours results but "every pillar counts". Commonly published weights: Strategic Challenge & Objectives 23.3%, Insight & Strategic Idea 23.3%, Bringing the Idea to Life 23.3%, Results 30%. [weights unverified] | — | Big ideas must link insight → idea → execution → measurable objective. |
| **Cannes Lions** [unverified] | Juries weigh idea, strategy, execution and impact/results, with weights that differ by Lion (e.g. Creative Effectiveness weights results heavily, craft Lions weight execution). | — | Don't use award logic alone. IPA shows it has drifted from effectiveness. |
| **Distinctiveness tests** | *Cover-the-logo*: hide the brand. Could you still tell whose ad it is? *Competitor swap*: put a competitor's name on it. Does it still work? (If yes, fail.) Ties to System1 Fluency and Byron Sharp / Ehrenberg-Bass distinctive brand assets. [concepts widely used] | — | Hard gate for headlines and big ideas. |

### B3. Copy pre-testing methods copybro can simulate

1. **Monadic vs sequential review.** Judge each variant alone first (monadic) to avoid contrast effects, then rank side by side.
2. **Synthetic audience panel.** Score from 3–5 persona perspectives taken from the interview (decision-maker, user, sceptic). Take the median, not the mean, to limit one persona's enthusiasm.
3. **Recall proxy.** After reading 10 variants, which 3 would a reader remember? Stand-in for branded memorability.
4. **Brand-linkage proxy.** Strip the brand name. Can the persona guess the brand? (Fluency proxy.)
5. **Paraphrase test (communication).** Ask the persona to restate the message in a sentence. If the paraphrase misses the intended takeaway, the line fails on communication.
6. **Live A/B as ground truth.** Model scores only predict. Recommend in-market split tests (RSA asset ratings, Meta/LinkedIn creative tests) and feed the winners back into the brand's memory.

**Caveat:** model-simulated testing is a screening heuristic, not research. Don't present scores as predicted sales.

### B4. How to build a weighted rubric (method)

1. Pick criteria that map to **evidence-backed drivers**: attention/impact, branding, emotion, distinctiveness, communication clarity, persuasion/motivation, strategic fit.
2. Use **gates** (pass/fail) for non-negotiables so a beautiful line with a compliance or AI-ism failure can't win on points.
3. Use **anchored 1–5 scales**: write a description for 1, 3 and 5 so scoring stays consistent across runs.
4. **Weight** by job. Headlines lean on impact and distinctiveness. Big ideas lean on strategic fit and longevity.
5. **Calibrate.** Score 5–10 of the brand's known winners and losers, then adjust weights until the ranking matches reality.
6. **Ask for the reason first, then the score.** The scorer writes its justification for each criterion before giving the number, which reduces halo effects.
7. **Tiebreak** on distinctiveness, then on specificity.

### B5. Proposed Rubric 1: Headlines and ad copy

**Gates (any fail = out):**
- G1 AI-ism checker: PASS (Part A thresholds).
- G2 Truth: every claim, number and name traceable to the brief. No fabrication.
- G3 Compliance: within legal and brand restrictions from the interview.
- G4 Swap test: a competitor's name can't be dropped in without the line breaking.

**Scored criteria (1–5 each, weighted to 100):**

| # | Criterion | Weight | 1 = | 3 = | 5 = | Source logic |
|---|---|---|---|---|---|---|
| 1 | **Impact / stopping power** | 20 | Wallpaper. A scroller wouldn't pause. | Noticeable but expected. | Surprising, tension-creating, or arresting first words. | Trott (impact), ABCD Attract, System1 surprise |
| 2 | **Single-minded clarity** | 15 | Two or more messages, or a confusing one. | One message, but it takes effort to get. | One message, understood in about 2 s; paraphrase test passes. | Trott (communication) |
| 3 | **Specificity / visualisable** | 15 | Abstract benefits only. | One concrete element. | A picture forms; contains a number, name, or sensory detail. | Harry Dry (visualise), C1 |
| 4 | **Distinctiveness / ownability** | 15 | Category cliché. | Fresh phrasing of a common claim. | Only this brand could say it; uses a brand asset or proof. | Harry Dry (nobody else), Kantar "different", cover-the-logo |
| 5 | **Customer relevance / persuasion** | 15 | Talks about the brand, not the reader. | Benefits the reader generically. | Hits a documented pain or desire from the interview; motivates action. | Kantar "meaningful", Trott (persuasion) |
| 6 | **Emotional pull** | 10 | Flat or negative-cold. | Mild interest. | Evokes a positive, intense feeling (delight, surprise, recognition). | System1 Star logic |
| 7 | **Brand linkage** | 5 | Brand could be anyone. | Brand mentioned. | Brand is integral to the line or its payoff. | System1 Fluency, ABCD Brand |
| 8 | **Format fit and voice** | 5 | Wrong length or tone for the channel. | Fits. | Fits and sounds like the brand voice captured in the interview. | Channel specs |

**Score** = Σ(score × weight) / 5, giving 0–100. **Ship threshold:** ≥70. **Hero candidate:** ≥80, with no criterion below 3. Ties: Distinctiveness, then Specificity.

### B6. Proposed Rubric 2: Big ideas (campaign platforms)

**Gates:**
- G1 Expressible in one sentence of ≤15 words (the "idea on a T-shirt" test).
- G2 Built from a stated insight (a human truth plus a tension), not from a product feature.
- G3 Passes the competitor-swap and cover-the-logo tests.
- G4 Its articulation passes the AI-ism checker (no "reimagined", "unlock", or strawman "not X but Y").

| # | Criterion | Weight | 1 = | 3 = | 5 = | Source logic |
|---|---|---|---|---|---|---|
| 1 | **Insight strength** | 20 | A category fact anyone knows. | True and relevant. | A non-obvious human truth that makes the audience nod ("that's so me"). | Effie insight pillar |
| 2 | **Strategic fit** | 15 | Disconnected from the business objective. | Plausibly supports it. | Clearly drives the stated objective and audience behaviour. | Ogilvy Q4, Effie objectives |
| 3 | **Surprise / "gasp"** | 15 | Predictable. | Interesting. | Makes you wish you'd thought of it. | Ogilvy Q1–Q2, System1 surprise |
| 4 | **Ownability / distinctiveness** | 15 | Generic. | Differentiated wording. | Only this brand can credibly own it; builds a distinctive asset. | Ogilvy Q3, Kantar different, Sharp |
| 5 | **Campaignability / longevity** | 15 | One execution only. | 3–5 executions. | Endless executions across channels and years. | Ogilvy Q5, IPA long-term thinking |
| 6 | **Emotional potential** | 10 | Rational only. | Some feeling. | Strong, positive emotional territory. | System1 Star, Binet & Field |
| 7 | **Simplicity** | 5 | Needs explaining. | Gets there. | Instantly graspable. | Trott (communication) |
| 8 | **Proof-ability** | 5 | No proof possible. | Some proof points exist. | The brand has evidence that makes the idea believable. | Effie results logic |

**Score** to 0–100 as above. **Advance to copy:** ≥72, with Insight ≥4 and Ownability ≥4. Present the top 2–3 ideas with scores *and* the one-line reason per criterion, so the human decides.

### B7. Scoring hygiene

- The checker and the scorer are separate passes. **The AI-ism gate runs before scoring**, so bland AI copy can't win on "clarity".
- Score in randomised order. Don't let the scorer see which principle generated which variant.
- Report a confidence note: model scoring is a screen, and in-market testing decides.

---

## Sources (actually used in this session)

- Kobak et al., "Delving into LLM-assisted writing in biomedical publications through excess vocabulary", *Science Advances* 2025: https://arxiv.org/html/2406.07016v5 ; https://arxiv.org/abs/2406.07016v5 ; https://github.com/berenslab/llm-excess-vocab
- Liang et al., "Monitoring AI-Modified Content at Scale" (ICLR/NeurIPS reviews): https://arxiv.org/pdf/2403.07183v1.pdf ; https://openreview.net/pdf/387754028a844300fa28d67c2c2d9ac7a8ca3182.pdf
- blader/humanizer SKILL.md (paraphrases Wikipedia "Signs of AI writing"; includes false-positive section): https://cdn.jsdelivr.net/gh/blader/humanizer@main/SKILL.md
- Pangram, "Walking Through AI's Most Overused Phrases": https://www.pangram.com/blog/walking-through-ai-phrases ; Pangram AI phrases list: https://www.pangram.com/resources/most-common-ai-phrases
- GPTZero, AI Patterns: https://gptzero.me/news/ai-patterns/
- Inc. (Graphite model-tell studies, 2026): https://www.inc.com/chris-morris/wondering-if-ai-wrote-that-document-these-are-the-surprising-new-clues/91413963
- Decrypt (Washington Post ChatGPT message analysis): https://decrypt.co/348923/5-biggest-tells-something-written-ai
- TechCrunch on "not just X, it's Y" / Barron's / Pangram: https://techcrunch.com/2026/04/20/ai-writing-its-not-just-this-its-that-barrons/
- Coverage of The Atlantic on negative parallelism: https://aiweekly.co/node/6324 ; https://completeaitraining.com/news/the-ai-writing-tic-its-not-x-its-y-persists-as-chatbots.md
- Max Read on Sam Kriss (NYT Magazine), "Why does AI write like that": https://maxread.substack.com/p/will-ai-writing-ever-be-good
- Em dash: TechCrunch https://www.techcrunch.com/2025/11/14/openai-says-its-fixed-chatgpts-em-dash-problem/ ; Gizmodo https://gizmodo.com/chatgpt-achieves-a-new-level-of-intelligence-not-using-the-em-dash-2000686253
- Paul Graham "delve": https://clone.businessday.ng/?p=829967 ; Simon Willison https://simonwillison.net/2024/Apr/18/delve
- Originality.ai on common ChatGPT words: https://originality.ai/blog/can-humans-detect-chatgpt
- LinkedIn AI-post analysis (directional): https://dev.to/adrianvegaresearch/i-analyzed-500-ai-generated-linkedin-posts-heres-what-they-all-have-in-common-2h36 ; broetry: https://liveinthefuture.org/stories/linkedin-thought-leadership-ai-authenticity-crisis
- Novelist false-positive test (anecdotal): https://linkedin.com/in/wcbryant
- Marketing cliché lists: https://microcopyexamples.substack.com/p/avoid-landing-page-words ; https://ruben.substack.com/p/delve ; https://jc-aiwiki.pages.dev/ai-video-content/banned-ai-patterns ; https://digitalthriveai.com/en-ca/resources/content-marketing/10-buzzwords-to-banish-from-your-content-marketing-vocabulary/ ; https://www.boxuk.com/wp-content/uploads/2025/09/ChatGPT-Avoids.pdf
- System1 metrics: https://system1group.com/uncategorized/our-metrics-explained ; https://system1group.com/?p=5678 ; https://system1group.com/test-your-ad-old ; https://system1group.com/blog/are-short-term-advertisers-doomed ; https://www.thedrum.com/news/2022/04/04/kellogg-s-paramount-general-mills-claim-top-spots-system1-s-best-us-ads-march ; https://system1group.com/?p=24151
- Kantar: https://www.kantar.com/inspiration/agile-market-research/how-top-advertisers-measure-creative-effectiveness ; https://www.kantar.com/Press-Center/Kantar-introduces-LINK-the-next-generation-of-ad-testing ; https://www.kantar.com/Solutions/Creative
- Nielsen / NCS 2017: https://www.marketingcharts.com/television-80662 ; https://www.nielsen.com/insights/2017/when-it-comes-to-advertising-effectiveness-what-is-key/
- IPA / Peter Field, *The Crisis in Creative Effectiveness*: https://ipa.co.uk/knowledge/publications-reports/the-crisis-in-creative-effectiveness
- Effie judging page: https://www.effie.org/effie-awards/judging/

**Not verified this session (search budget exhausted):** Effie pillar weights, Cannes Lions weights, Google ABCD lift figures, Harry Dry's exact test wording, Trott's 89% figure, Ogilvy's exact five-question wording, Field's 2010/11 efficiency multiple, Ipsos specifics. These are flagged **[unverified]** inline. Verify them before quoting externally.

---

Part of copybro. Compilation and summaries Copyright © 2026 Tania Chakraborty. All rights reserved. Original works cited remain the property of their authors and publishers.

# 05 — Channel & Format Craft (copybro knowledge base)

Stream: how copy has to change depending on where it runs, how copy and image work together, how objectives map to copy, testing, and compliance.
Research date: 2026-11-27. Every spec below was checked on that date against the source named. Platforms change limits often, so copybro should tell users to confirm in the live ad builder before launch.
Labels: **[OFFICIAL]** = platform or regulator doc. **[INDUSTRY]** = research firm, trade body or vendor data. **[RULE OF THUMB]** = practitioner convention, not a platform rule. **[UNVERIFIED]** = seen only in secondary sources or partly conflicting, so treat with caution.

---

## 1. Placement spec table

"Recommended" is the length that shows without truncation, or the length the platform advises. "Max" is the hard field limit. Characters include spaces.

### LinkedIn

| Field | Recommended | Max | Source (checked 2026-11-27) |
|---|---|---|---|
| Single image: introductory text | 150 | 600 | LinkedIn Business ads guide [OFFICIAL]; 600 max from LinkedIn Help / Brandwatch |
| Single image: headline | 70 | 200 | LinkedIn Business ads guide [OFFICIAL] |
| Single image: description (LAN only) | 70 | — | LinkedIn Business ads guide [OFFICIAL] |
| Single image: image ratio | 4:5 vertical advised (1.91:1 and 1:1 also supported) | — | LinkedIn Help a426534 [OFFICIAL] |
| Carousel: intro text | 150 (truncation) | 255 | LinkedIn Help 88137 [OFFICIAL] |
| Carousel: card headline | 45 (URL or Lead Gen CTA); max two lines | 45 | LinkedIn Help 88137 [OFFICIAL]. Some third-party guides give 30 with Lead Gen Form [UNVERIFIED, older] |
| Carousel: cards | — | 2–10 | LinkedIn carousel specs [OFFICIAL] |
| Video: intro / headline | 150 / 70 | 600 / 200 | LinkedIn Help 85306; mirrored by third-party spec hubs [OFFICIAL/INDUSTRY] |
| Video: emoji limit | — | More than 4 emojis or repeated symbols can get the ad rejected | LinkedIn Help 85306 [OFFICIAL] |
| Document ad: intro / headline | 150 / 70 | — | Third-party spec hubs [INDUSTRY]. File: PDF/DOCX/PPTX up to 100 MB, 300 pages (LinkedIn ads guide [OFFICIAL]). Under 10 pages advised [INDUSTRY] |
| Thought Leader Ad | The member's own post, unedited | No headline or intro can be added. No CTA button. Multi-image, poll and document posts can't be promoted | LinkedIn TLA specs [OFFICIAL] |
| Message ad: subject | Short | 60 | LinkedIn Help 68895 [OFFICIAL] |
| Message ad: body | Under 500 | 1,500 | LinkedIn Message Ads guide PDF [OFFICIAL] |
| Message ad: CTA button | — | 20 | LinkedIn Message Ads PDF [OFFICIAL] |
| Message ad: in-body hyperlink text | — | 70; up to 3 links | LinkedIn Help 68895 [OFFICIAL] |
| Conversation ad: message text | Keep short (500 or less advised in LinkedIn guide) | 8,000 | LinkedIn conversation ad specs [OFFICIAL] |
| Conversation ad: CTA button | — | 25; up to 5 per message | LinkedIn conversation ad specs [OFFICIAL] |
| Conversation ad: emoji | — | 10 per message layer | LinkedIn click-to-message specs [OFFICIAL] |
| Text ad: headline / description | — | 25 / 75 | LinkedIn text ads specs [OFFICIAL] |
| Spotlight ad: headline / description / CTA | — | 50 / 70 / 18 (follower/dynamic); spotlight 25 / 75 / 18 | Seer Interactive, Statusbrew [INDUSTRY, UNVERIFIED on current LinkedIn page] |

### Meta (Facebook / Instagram)

| Field | Recommended | Max | Source |
|---|---|---|---|
| Primary text (feed, stories) | 125 (shows before "more") | 2,200 (Instagram caption limit; practical) | Meta recommendation as relayed by Sprout Social, Metadata.io, Shopify [INDUSTRY]. Meta's own Ads Guide shows recommendations per placement |
| Headline | 27–40 (FB Feed shows about 27; IG/Stories 40) | ~40 recommended; longer truncates | Sprout Social, adsuploader [INDUSTRY] |
| Description | 25–30 | — | [INDUSTRY] |
| Reels: primary text / headline | Primary ~40–72 and short; headline short | — | Shopify, Strike Social [INDUSTRY, UNVERIFIED, sources conflict] |
| 9:16 safe zone (Stories / Reels / vertical feed) | Keep top ~14%, bottom ~35%, sides ~6% clear of text and logos. With a disclaimer, keep bottom ~40% clear | — | Meta Ads Guide percentages as reported by several 2026 trackers. Meta's help page just says keep the edges clear [INDUSTRY, near-OFFICIAL] |
| Ads per ad set | No fixed cap. Meta dropped its "max 6 ads" advice in 2025 and now advises **creative diversification** | — | Jon Loomer quoting Meta docs [INDUSTRY] |

### Google

| Field | Recommended | Max | Source |
|---|---|---|---|
| RSA headlines | Give 8–15 unique ones (Ad Strength rewards quantity and diversity) | 30 chars each; 3–15 | Google Ads Help 7684791, 6167114 [OFFICIAL] |
| RSA descriptions | Give all 4 | 90 chars each; 2–4 | Google Ads Help [OFFICIAL] |
| RSA display path | — | 2 × 15 | Google Ads Help 6167114 [OFFICIAL] |
| RSA per ad group | 1 at "Good" or "Excellent" Ad Strength | 3 enabled RSAs | Google Ads Help 7684791 [OFFICIAL] |
| Pinning | Avoid. If you must, pin 2–3 assets to the same position | — | Google Ads Help 9921843 [OFFICIAL] |
| Sitelink text / descriptions | Short | 25 / 2 × 35 | Google Ads Help 2375416; API ref [OFFICIAL] |
| Callout / structured snippet value | — | 25 | Google Ads Help 12073962 [OFFICIAL]; snippet 25 [INDUSTRY] |
| PMax headlines | 11+; include at least one of 15 chars or fewer | 30 chars; 3–15 | Google Ads Help 14143250 [OFFICIAL] |
| PMax long headlines | 2+; aim for at least 30 chars | 90; 1–5 | Same [OFFICIAL] |
| PMax descriptions | 4+ | 90; 2–5 (one of 60 or fewer is often required [UNVERIFIED]) | Same [OFFICIAL] |
| PMax / Demand Gen business name | Exact domain or verified name, no promo text | 25 | Google Ads Help 14528373 [OFFICIAL] |
| Demand Gen (image) headline / description | At least 3 unique | 40 / 90; up to 5 each | Google Ads Help 13704860, 17140672 [OFFICIAL] |
| Demand Gen (video) headline / long headline / description / CTA | At least 3 each | 40 / 90 / 90 / 10 | Google Ads Help 17141078 [OFFICIAL] |
| Responsive display: headline / long headline / description | Don't repeat the description; keep the business name out of the headline | 30 (up to 5) / 90 / 90 (up to 5) | Google Ads Help 9050310 [OFFICIAL] |
| YouTube skippable in-stream companion headline / CTA | — | ≤15 / ≤10 | Google Ads Help 6055025 [OFFICIAL] |

### YouTube video formats

| Format | Length | Notes | Source |
|---|---|---|---|
| Bumper | 6s max, non-skippable | One short, memorable message. Show the product on screen for recall | Google Ads Help 2375464; Think with Google bumper study [OFFICIAL] |
| Non-skippable in-stream | 7–15s (30s on CTV) | Full message delivered | Google Ads Help 11462260 [OFFICIAL] |
| Skippable in-stream | Any length; skippable after 5s | Google's guide by objective: awareness :15–:20, consideration 2:00–3:00, action :15–:20 | Google Ads Help 6055025 [OFFICIAL] |

### TikTok, X, Reddit, Pinterest

| Field | Recommended | Max | Source |
|---|---|---|---|
| TikTok in-feed ad caption | Keep within 100 Latin / 50 CJK so "See more" doesn't cover it | 1–100 (Latin) | TikTok Ads Help (reservation in-feed, TopView) [OFFICIAL] |
| TikTok on-screen text pace | 5–10 words per second | — | TikTok Ads Help, creative best practices [OFFICIAL] |
| TikTok creatives per ad group | 3–5 creatives, 3–5 ad groups per campaign | — | TikTok Ads Help [OFFICIAL] |
| X post copy | — | 280 (each link uses 23, leaving 257) | X Business creative specs [OFFICIAL] |
| X website card headline | ~50 [INDUSTRY] | 70 | X Business creative specs [OFFICIAL] |
| X poll option | — | 25 each | X Help [OFFICIAL] |
| Reddit headline | Under 150 (Reddit 2026 study); ~80–100 to avoid mobile truncation | 300 | Reddit 2026 Creative Best Practices via PPC Land [INDUSTRY/OFFICIAL]; Strike Social [INDUSTRY] |
| Reddit text/free-form body | Short | 40,000 | [INDUSTRY] |
| Pinterest title | First ~40 chars show in feed | 100 | Pinterest product specs [OFFICIAL] |
| Pinterest description | Used for relevance, not shown in feed | 500 | Pinterest specs [OFFICIAL] |
| Pinterest image ratio / video length | 2:3 (1000×1500); video 6–15s advised | — | Pinterest specs [OFFICIAL] |

### Non-digital and owned channels (rules of thumb)

| Medium | Copy budget | Source |
|---|---|---|
| Billboard / roadside OOH | 7 words or fewer, one idea; viewing time about 4–5 s | Lamar design tips; Clear Channel; IBOUSA [INDUSTRY] |
| Trade show booth headline | ~6 words; readable in about 3 s (about 10 ft of walking); key line high, above ~5–6 ft | Exhibitor Magazine; Freeman; GES [INDUSTRY] |
| Radio / audio | ~75 words per 30s, ~150 per 60s, ~40 per 15s. Spotify advises 60–80 words max per :30 | Killer Spots; Spotify Advertising [INDUSTRY/OFFICIAL-Spotify] |
| TV / video script | :30 ≈ 65–85 spoken words | Truscribe, Boords [RULE OF THUMB] |
| Email subject | Front-load the first 35–40 chars; mobile shows ~33–43 | Litmus; ActiveCampaign [INDUSTRY] |
| Email preheader | 40–90 chars, with the meaning landing in the first 40 | Litmus via Knak; Listrak [INDUSTRY] |
| Display banner animation | 15 s max, 3 loops max | IAB via Apple Ads guide / Seer [INDUSTRY] |

---

## 2. Per-channel copy rules

### LinkedIn (B2B default)
- Put the hook in the first ~150 chars of intro text. Everything after that sits behind "see more", and on some objectives that click is billed. Use the headline as a second message, not a repeat of the intro.
- Run **4–5 ads per campaign**. LinkedIn says campaigns with more ads usually reach more of the audience. Its Help Center also advises keeping 3–4 headline variations live per ad set, then pausing the losers.
- Thought Leader Ads: copybro writes the *member's post* in that person's voice, and the person approves and publishes it. The brand can't edit the post afterwards, so get it right first time, keep links inside the post, and expect no CTA button. Third-party benchmark data has TLAs well ahead of single-image ads on CTR [INDUSTRY, ZenABM, UNVERIFIED independently].
- Message and Conversation ads read as a DM. Keep them conversational, make the sender a real person, write subject lines with a clear value exchange, and keep the body under ~500 chars. Conversation ads need a 3–5 layer tree with 2+ buttons per layer [INDUSTRY]. LinkedIn adds a "Not interested" button automatically.
- Text ads: 25/75 chars, desktop only. Name the audience or the offer outright ("CFOs: close books in 3 days").
- Document ads: the first page is the ad. Write a cover headline that works as a thumbnail, and put the payoff before the lead-gen gate.

### Meta (feed, stories, reels)
- Lead with the benefit or hook in the first 125 chars. Headlines of ~27–40 chars sit under the image and should give the reason to click.
- Stories and Reels: design for 9:16 with sound on but captioned. Keep text out of the top 14%, bottom 35% and side 6%.
- Creative diversification beats variants. Since the 2025 Andromeda changes, Meta rewards ads that are *conceptually* different (different angle, persona, format, hook), not copy tweaks of one idea. Practitioners who tested 25–50 ads per ad set saw no clear gain from sheer volume [INDUSTRY, Jon Loomer].

### Google Search (RSA)
- Write every headline so it works in any position and next to any other headline. Make them unique: no near-duplicates, and a mix of keyword, benefit, proof, offer and CTA.
- Put the main keyword in several headlines. Ad Strength mainly scores how well assets match keywords. If a keyword runs over 30 chars, put it in a description.
- Pin only for legal or brand must-haves, and then pin 2–3 alternatives to the slot. Ad Strength doesn't directly affect whether an ad can serve, but Google reports moving from Poor to Excellent averages +15% conversions [OFFICIAL claim].
- Sitelinks of 25 chars or fewer, short ones preferred. Callouts of 25 or fewer for standard features (free shipping, no contracts).

### PMax / Demand Gen / Display
- Give the full asset range: include one headline of 15 chars or fewer (for small slots), long headlines of at least 30 chars, and descriptions that don't repeat headlines.
- Responsive display: keep the business name out of headlines (it shows separately), and don't duplicate description text.
- Demand Gen on Shorts can show any headline, long headline or description *as* the description, so every line has to stand on its own.

### YouTube (ABCD — Google/Kantar)
- **Attention:** get to the heart of the story quickly with tight framing and pace. Use bright, high-contrast visuals, and back the message up with audio and text.
- **Branding:** brand early, often and richly. Audio brand mentions make on-screen branding work harder ("see and say").
- **Connection:** show people, keep to one simple message, and use humour, surprise or intrigue.
- **Direction:** give a deliberate CTA that matches the objective, said in voice-over as well as on screen.
- By objective: awareness = audio hook plus brand front and centre. Consideration = show how the product works plus urgency. Action = "make the product the ad", be exact, and ask only once the context is set. Full-funnel = CTAs throughout, getting more direct as the ad goes on.
- Google reports that ads following ABCD showed a 30% lift in short-term sales likelihood and 17% in long-term brand contribution (Google/Kantar 2021) [OFFICIAL claim].
- Bumpers: one claim only, product on screen. Six seconds can't explain anything new, so use bumpers to reinforce longer spots.

### TikTok
- Land the value proposition in the first 3 seconds and the hook within 6. TikTok says ~90% of ad recall impact is captured in the first 6 seconds [OFFICIAL claim].
- Structure: Hook, then Body (product and brand woven in), then Close (clear CTA). Make it "TikTok-first": shot vertically, featuring people or creators, following category norms, using trends as templates.
- Caption at 100 chars or fewer, on-screen text at 5–10 words per second, always use sound. Refresh creative when delivery keeps falling. Add new creatives to the existing ad group.

### X
- Keep posts to 1–2 short sentences with one link. The 70-char card headline carries the click reason. Write in a conversational, timely register; topical replies and polls work for engagement [RULE OF THUMB].

### Reddit (2026 study, ~150k ads, 7k advertisers)
- Headlines under 150 chars that sound like speech: questions and first- or second-person phrasing.
- Make at least 1 in 3 headlines unique (+12.4% CVR).
- **Image overlay text lowered CVR by ~13%** unless it was about urgency (deadline, discount, strong CTA). **Video captions lifted CVR by ~8%.**
- A logo raised image CVR by 108%, best placed top-left or lower-right. People in context beat studio product shots. 4:5 beat 1:1 and 16:9. Videos under 6 s converted best.
- Tone: lo-fi and community-native. Avoid corporate polish and stock photos [INDUSTRY].

### Pinterest
- Write titles as search queries: the first ~40 chars show and drive discovery. Use text overlay because many people watch with sound off. Put a subtle logo on every Pin, but avoid the lower-right corner where icons sit. Make separate Pins per country so they can be localised [OFFICIAL].

### Programmatic display banners
- Treat them like billboards: about 2–3 s to land [INDUSTRY]. Build in four layers: logo, headline, image and CTA button, with the CTA visually distinct and placed bottom or right.
- Animated banners: 15 s max and 3 loops max. Frame 1 has to work as a static (brand plus value proposition), and the end frame should hold brand plus CTA. Use 2–4 frames: hook, benefit, offer/CTA. Give every banner a border [INDUSTRY].

### Out-of-home
- 7 words or fewer, one idea, bold sans-serif type, high contrast. Lamar puts exposure at 4–5 s. Test it with the OAAA mockup tool.
- System1, Lumen and JCDecaux "perfect digital poster" work: brand is boss, so use a bigger logo, less copy and a bigger CTA. Fluent devices (recurring characters or assets) carry across TV, OOH and digital [INDUSTRY].
- Contextual or dynamic DOOH (weather, time, location, live data): the Clear Channel, JCDecaux and Posterscope "Moments of Truth" study reported +17% spontaneous recall and +16% sales uplift for contextually relevant messages [INDUSTRY, 2020 study, UK].

### Print
- Headline and visual work as a pair (see §3). DDB/Krone-era convention: big picture, short headline, body copy that rewards the reader. Ogilvy-era convention: headline under the picture, captions get read [RULE OF THUMB, not re-verified this session].

### Radio and audio (write for the ear)
- One idea only, conversational, with contractions. Avoid abstract words and name things listeners can picture. Skip cliché openers like "picture this" [INDUSTRY].
- Word budgets: :15 ≈ 40, :30 ≈ 75, :60 ≈ 150. Spotify recommends 60–80 words per :30 because fewer words gave better recall. It also advises getting the brand into the first 5 s, ideally as the last word of the opening sentence, and using two or more brand mentions (3× favourability vs one, per Spotify). Repeat and spell out URLs and codes [OFFICIAL-Spotify].
- Westwood One's rule of thumb: brand within the first 2 s, about 5 mentions per :30 [INDUSTRY].

### Podcast host reads
- Brief with **talking points, not a rigid script**: 3–5 bullets (claims, offer, code, mandatory legal lines). Let the host tell a personal story. Rotate the points after 3–4 reads so they don't go stale [INDUSTRY].
- Host reads earn trust, which makes them good for launches. Spotify's research found brand metrics were about the same for host-read and voice-talent ads, even though listeners say they prefer host reads. Acast and Nielsen claims of +37% conversion and +50% intent are vendor data [INDUSTRY, conflicting].
- Disclosure: a personal endorsement by a paid host is an endorsement under FTC and ASA rules, so it needs clear "ad" or "sponsored" framing (see §6).

### TV and online video scripts
- Use the two-column A/V format: VIDEO on the left in caps with shot sizes and timings, AUDIO on the right with VO, SFX, MUSIC and SUPER (on-screen text) [INDUSTRY].
- Open on an action in the first 3 s, not a logo card. Brand early (ABCD). One message. Write the :30 first and cut the :15 and :06 from it so all three carry the same idea.

### Email
- Read the subject and preheader as one unit. The subject hooks in the first 35–40 chars. The preheader adds detail or a second benefit in 40–90 chars and never repeats the subject. Sender name matters as much as either.
- Body: one primary CTA, buttons over text links, and alt text on images because images are often blocked [RULE OF THUMB].

### Landing page message match
- The headline the visitor lands on should repeat the promise and the keywords of the ad they clicked: same offer, same words, same visual feel (the "scent"). Unbounce/Oli Gardner also advise a 1:1 **attention ratio** (one goal, one CTA per campaign page) [INDUSTRY]. Vendor case studies report big lifts but are not independently verified.

### Direct mail
- Following Vögele's eye-flow research: people treat a mail pack like a salesperson at the door, looking for "what's in it for me" and answering little "yes" questions. The eye goes to name and address first, so put envelope teaser copy near them. Readers jump to the signature and **P.S.**, so restate the offer and deadline in the P.S. One-line paragraphs read as subheads [INDUSTRY, SOFII/Vögele summaries].

### Event / trade show / banner stands
- Use three zones. *Attraction* (high, hanging signs): logo plus one benefit line of ~6 words. *Mid-range* (5–8 ft): 2–3 proof points. *Conversation* (0–6 ft): demo and detail. Nothing important below waist height, because people and furniture will block it [INDUSTRY].

### Sales collateral headlines
- Make the headline the outcome the buyer wants, in their words, and give the proof immediately below. For B2B, write for the buying group as well as the individual (see §4) [RULE OF THUMB].

---

## 3. Copy + image rules

**Principles**
1. **1 + 1 = 3. Picture and headline must not say the same thing.** DDB rule as recalled by its alumni: if picture and headline say the same thing, one of them is redundant, so build "frisson" between them (Monocle on DDB/Krone). The image shows; the line twists, reframes or pays it off.
2. **One focal point.** One hero subject, one message, one CTA. YouTube's ABCD says avoid competing elements. Booth and OOH guidance say one visual focus, not five.
3. **Text on image: as little as possible.** Meta's 20% rule is retired, but less text still tends to perform better [INDUSTRY]. Reddit's 2026 data shows overlay text hurt image CVR (-13%) unless it signalled urgency, and helped video (+8% with captions). So: on statics, the headline lives in the platform text field, and overlay is kept for offers, deadlines or a ~3–6 word hook. On video, always caption.
4. **Thumb-stop.** Faces, people in context and motion all stop the scroll. Use tight framing (ABCD) and bright, high-contrast visuals that read on a phone at arm's length. Show the product or the brand early.
5. **Brand visibly.** A logo on image ads lifted Reddit CVR by 108%. Corner placement has to avoid platform UI (Pinterest: not lower-right; Meta 9:16: outside the edge zones).
6. **Mobile legibility.** Design at the 4:5 or 9:16 crop first. Overlay text should be large: rough guide, 40 px+ on a 1080 px canvas [RULE OF THUMB, UNVERIFIED]. Use bold sans-serif and no more than two type sizes.
7. **Accessibility.** WCAG 2.x AA requires **4.5:1 contrast** for normal text and **3:1 for large text** (18 pt, or 14 pt bold), and this includes text baked into images. Logotypes are exempt from contrast but still need alt text. Alt text should describe what matters (TikTok suggests under 125 chars). Never rely on colour alone to carry meaning. Caption all video.

**How copybro briefs an image (visual concept line)**
For every ad, write a short block:
- **Concept line** (one sentence): what the viewer *sees* and what it means. Example: "A contact-centre agent leaning back, headset off, queue screen showing zero."
- **Focal point / crop**: subject, framing (CU/MS/WS), ratio(s), where empty space is left for text.
- **Tension with headline**: how the picture and line differ (1+1=3 check).
- **On-image text** (if any): ≤6 words, placed inside the safe zone.
- **Brand cue**: logo position, colour, recurring asset.
- **Mood / light / casting** and **don'ts** (for example "no looking at camera", "no stock handshake").
- **Alt text** draft.
- **Accessibility check**: contrast 4.5:1 noted.

---

## 4. Objective → copy mapping

| Objective / stage | Job of the copy | Copy moves | Best formats | Primary metric |
|---|---|---|---|---|
| Awareness / brand building (the "95%") | Build memory links between the brand and buying situations (category entry points) for future purchases | Emotional, distinctive, broad reach. One simple idea, repeated assets, brand early. Soft or no CTA | Video, OOH, bumpers, Thought Leader Ads, audio | Reach, recall, brand lift, attention |
| Consideration | Show how it fits the buyer's life or job; reduce risk | Demonstrate how it works, proof (data, customer stories), comparison against the status quo, specific use cases, some urgency | Carousel, document ads, longer video, webinars, Demand Gen | Engaged views, dwell, CTR, content consumption |
| Conversion / activation (the "5%") | Turn intent into action now | Rational, exact, tangible offer. Keyword in the headline, one CTA, friction reducers (free trial, no card), deadline | Search RSAs, lead gen forms, retargeting, email | CVR, CPA, pipeline |
| Retargeting | Answer the objection that stopped them | Follow up on what they viewed, objection handling, social proof, offer, reminders that build urgency. Rotate creative because pools are small | Meta/LinkedIn retargeting, display, email | CVR, frequency-capped CPA |
| ABM | Make one account feel understood | Name the industry or company context (personalisation macros), account-specific pain, tailored proof. Avoid sounding creepy | LinkedIn matched audiences, conversation ads, direct mail, events | Account engagement, meetings |
| B2B buying group | Build consensus, not just individual desire | Lead with shared group outcomes, then role-specific variants (economic buyer: ROI; user: workflow; IT: security). Gartner found content relevant to the *group* made high-quality deals ~3× more likely, while individual-only relevance hurt consensus | Multi-persona LinkedIn sets, sales collateral | Buying-group coverage, deal quality |

Supporting evidence:
- **Binet & Field (IPA)**: on average about 60% brand and 40% activation is the most effective mix; *Media in Focus* (2017) said this still holds. Brand building = broad reach plus emotion; activation = tightly targeted plus rational. Les Binet advises against making one ad do both jobs. The ratio is an average and shifts by category; Media in Focus notes high-research categories need more brand [INDUSTRY].
- **95:5 rule** (Dawes, Ehrenberg-Bass for the LinkedIn B2B Institute, 2021): only ~5% of B2B buyers are in market at any time, so most ads should build future memory rather than push "buy now". LinkedIn's own leaders say spend splits stay around 50:50 to 60:40, not 95:5 [INDUSTRY].
- **Buying groups**: Gartner puts complex B2B purchases at 6–10 decision makers; Forrester's 2026 figure is 13 internal stakeholders [INDUSTRY].

**Frequency and wear-out**
- Kantar's tracking found no evidence of creative wear-out for TV ads on enjoyment, branding or persuasion. True wear-out is rare; what usually happens is media saturation. Digital ads do lose enjoyability between bursts in Kantar's data. System1 and Analytic Partners agree: marketers get bored before audiences do (Analytic Partners: 14 of 50,000+ creatives showed wear-out) [INDUSTRY].
- In practice: keep **brand/emotional** creative running for a long time. Refresh **performance/social** creative on signals: falling CTR, rising frequency, Meta's "Creative Fatigue" flag. On small B2B LinkedIn audiences, practitioners refresh every ~4–6 weeks [RULE OF THUMB].

---

## 5. Testing guidance

**How many variants per platform**
| Platform | Starting setup |
|---|---|
| LinkedIn | 4–5 ads per campaign; 3–4 headline variants live per ad set; pause losers after enough data [OFFICIAL] |
| Meta | No cap now. Run 3–6+ *conceptually distinct* ads per ad set (different angle, persona, format), not cosmetic variants [INDUSTRY] |
| Google RSA | 1 RSA per ad group with 10–15 headlines and 4 descriptions; test big changes through Experiments or Ad Variations [OFFICIAL] |
| TikTok | 3–5 creatives per ad group, 3–5 ad groups per campaign [OFFICIAL] |
| Reddit | At least 1 in 3 headlines unique [INDUSTRY] |
| Email | Subject line A/B on 10–20% splits before full send [RULE OF THUMB] |

**A/B test design for copy**
1. **Hypothesis first**: "A loss-framed headline will raise CTR among ops leaders, because…"
2. **One variable per test** (headline, *or* image, *or* CTA). Test big swings (a different message angle) before micro-wording.
3. **Even split**: Google advises 50/50 for experiments and a cookie-based split for creative tests so each user sees one version; with audience lists, use 10k+ users.
4. **Pick the metric that matches the objective** (CTR for hooks, CVR/CPA for offers, brand lift for awareness). Set significance at 90–95% (Search Ads 360 uses thresholds like these).
5. **Run long enough**: cover full weekly cycles and get past the learning phase. Don't call results early.
6. **Log learnings** as rules ("proof-led beats question-led for CFOs") so the next brief starts from them.
7. Platform "dynamic creative" and asset reports are exploratory, not controlled tests. Use Experiments or split tests when you need a decision.

**copybro scoring hook**: before testing, score each variant against channel fit (fits limits and safe zones, hook within the visible area), clarity (one idea), distinctiveness, brand linkage (brand early or visible), CTA match to objective, and compliance (§6).

---

## 6. Compliance checklist

**Claims and substantiation**
- [ ] Every objective claim (numbers, speed, savings, "#1", "fastest", "leading") has documentary evidence *before* it runs. That applies under the FTC Act (US), CAP Code rule 3.7 (UK) and the ASCI Code Ch. I (India: claims of fact must be capable of substantiation when ASCI asks).
- [ ] **Superlatives**: the ASA treats unqualified superlatives ("best", "No.1") as comparisons against *all* competitors, so they need objective data. Consumer-perception surveys alone have failed. "No.1" is usually read as "best-selling", unless it is clearly qualified (for example "rated No.1 on Trustpilot", which is then a factual claim about the rating). Puffery is fine only when nobody would read it as objective.
- [ ] Qualifications (asterisks, small print) must not contradict the headline and must be clear. Put legally required text in LinkedIn intro text or the conversation ad footer, and keep Meta disclaimers inside the bottom safe zone.

**Comparative advertising**
- [ ] If a consumer can identify even one competitor, the UK comparison rules apply (CAP 3.33–3.38). The comparison must be fair, like for like, on material, relevant, verifiable and representative features, and must not denigrate. Include enough information for the consumer to check the claim.
- [ ] US: comparisons must be truthful and substantiated. Lanham Act exposure comes from competitors, not just regulators [general knowledge, not re-verified this session]. India: ASCI allows comparisons that are factual, fair and don't disparage [INDUSTRY].

**Testimonials, endorsements, influencers**
- [ ] FTC Endorsement Guides (revised 2023): disclose any **material connection** a significant minority of the audience wouldn't expect. The disclosure must be **clear and conspicuous**: hard to miss, easy to understand, in the same medium as the claim (spoken *and* on screen for video). Platform tools alone may not be enough. A discount code is not a disclosure. Testimonials claiming results need substantiation, and atypical results need the typical result disclosed.
- [ ] FTC Consumer Reviews and Testimonials Rule (in force 21 Oct 2024): no fake or AI-generated reviews or testimonials, none from people without real experience, no buying of sentiment-specific reviews, insider reviews must disclose, and no fake follower or view counts. Civil penalties apply. **copybro must never invent customer quotes, names or stats; it uses placeholders and flags them.**
- [ ] UK: paid influencer and host-read content must be obviously identifiable as advertising (for example "#ad" up front). ASA has published research on ad labelling in podcasts.
- [ ] India: ASCI influencer guidelines require a disclosure label on *every* post (a line in the bio doesn't count). The April 2025 update requires relevant qualifications for influencers making technical health, nutrition or finance claims. ASCI also issued guidelines on labelling synthetically generated (AI) content in ads on 29 Sep 2026 [INDUSTRY via Khaitan & Co summary].

**AI-generated imagery and people**
- [ ] Label AI or synthetic people and scenes where local rules require it (ASCI 2026). Never imply that a real person or customer endorses the product. Don't create lookalikes of real people.

**Localisation and transcreation**
- [ ] Pick **translation** for specs and legal text, **localisation** for UX, units and legal fit, and **transcreation** for headlines, puns and idioms. Transcreation starts from a *creative brief* (audience values, intended emotional response, how much licence to adapt, must-keep brand lines), not from the source text. Use back-translation to review it.
- [ ] Re-check claims and comparative rules per market. A claim allowed in one jurisdiction may not be allowed in another. Check character limits after translation, because German and Finnish run long and CJK counts as double width on Google and TikTok.

---

## Notes for copybro builders
- Specs drift (Meta safe zones were consolidated in 2026, and Meta's ad-count advice changed in 2025). The skill should date-stamp its spec table and tell the user to check the live ad preview.
- Two items here come from vendor-run studies (podcast conversion lifts, message-match case studies). Treat them as directional, not as proof.

---

## Sources (URLs actually used)
- LinkedIn single image specs: https://business.linkedin.com/advertise/ads/ads-guide/single-image-ads ; https://www.linkedin.com/help/lms/answer/a426534
- LinkedIn carousel specs: https://www.linkedin.com/help/lms/answer/88137 ; https://business.linkedin.com/advertise/ads/sponsored-content/carousel-ads/specs
- LinkedIn video specs: https://www.linkedin.com/help/linkedin/answer/85306
- LinkedIn ads guide (documents, TLA): https://business.linkedin.com/advertise/ads/ads-guide
- LinkedIn Thought Leader Ads specs: https://business.linkedin.com/advertise/ads/sponsored-content/thought-leader-ads/specs
- LinkedIn message ads: https://www.linkedin.com/help/linkedin/answer/68895 ; https://business.linkedin.com/content/dam/me/business/en-us/marketing-solutions/resources/pdfs/Message-ads-02.pdf ; https://www.linkedin.com/help/lms/answer/69552
- LinkedIn conversation ads: https://business.linkedin.com/advertise/ads/sponsored-messaging/conversation-ads/specs ; https://business.linkedin.com/advertise/ads/sponsored-content/click-to-message-ads/specs
- LinkedIn text ads: https://business.linkedin.com/advertise/ads/text-ads/specs
- LinkedIn sponsored content tips: https://business.linkedin.com/marketing-solutions/best-practices/ad-tips/sponsored-content-tips ; https://www.linkedin.com/help/lms/answer/71394
- ZenABM TLA benchmarks: https://zenabm.com/blog/linkedin-sponsored-post-specs.md
- Meta character limits (secondary): https://sproutsocial.com/insights/facebook-ad-sizes/ ; https://help.metadata.io/portal/articles/what-are-the-limitations-for-ad-text ; https://www.shopify.com/blog/facebook-ad-sizes ; https://adsuploader.com/blog/meta-ad-copy-specs
- Meta safe zones (secondary): https://www.lilachbullock.com/instagram-reels-safe-zone/ ; https://www.sirency.com/blog/instagram-reels-safe-zone ; https://blog.adnabu.com/meta-ads/meta-safe-zones/
- Meta creative diversification: https://www.jonloomer.com/meta-andromeda/ ; https://www.jonloomer.com/meta-andromeda-ad-retrieval/amp/
- Google RSA: https://support.google.com/google-ads/answer/7684791 ; https://support.google.com/google-ads/answer/6167114 ; https://support.google.com/google-ads/answer/9921843 ; https://support.google.com/google-ads/answer/6167115
- Google sitelinks/callouts: https://support.google.com/google-ads/answer/2375416 ; https://support.google.com/google-ads/answer/12073962
- Google PMax: https://support.google.com/google-ads/answer/14143250 ; https://support.google.com/google-ads/answer/14528373
- Google Demand Gen: https://support.google.com/google-ads/answer/13704860 ; https://support.google.com/google-ads/answer/17140672 ; https://support.google.com/google-ads/answer/17141078
- Google responsive display: https://support.google.com/google-ads/answer/9050310
- YouTube formats: https://support.google.com/google-ads/answer/2375464 ; https://support.google.com/google-ads/answer/6055025 ; https://support.google.com/google-ads/answer/11462260 ; https://business.google.com/ca-en/think/marketing-strategies/youtube-bumper-ads-making-big-impact-small-stories
- YouTube ABCD: https://support.google.com/google-ads/answer/14783551 ; https://www.youtube.com/intl/en_ae/ads/abcds-of-effective-video-ads ; https://www.thinkwithgoogle.com/intl/en-gb/marketing-strategies/video/guidelines-great-creative
- Google experiments: https://support.google.com/google-ads/answer/6261395 ; https://support.google.com/google-ads/answer/7438745 ; https://support.google.com/searchads/answer/6330538
- TikTok: https://ads.tiktok.com/resources/help/article/creative-best-practices?lang=en ; https://ads.tiktok.com/resources/help/article/tiktok-reservation-in-feed-ads-reach-frequency?lang=en ; https://ads.tiktok.com/business/library/Creative_Codes_ENG.pdf ; https://ads.tiktok.com/business/en/guides/what-is-ad-creative-guide
- X: https://business.x.com/en/help/campaign-setup/creative-ad-specifications ; https://help.x.com/en/business-and-advertising/creative-ad-specifications
- Reddit: https://ppc.land/reddits-2026-ad-creative-study-what-actually-moves-conversion-rates/ ; https://strikesocial.com/blog/reddit-ad-specs-complete-sizes-dimensions-and-safe-zones-guide/
- Pinterest: https://help.pinterest.com/business/article/pinterest-product-specs ; https://business.pinterest.com/creative-best-practices
- OOH: https://lamar.com/en/advertising-resources/design-tips ; https://clearchanneloutdoor.com/blog/7-road-tested-principles-for-creating-billboards-that-turn-heads-and-deliver-results/ ; https://www.thedrum.com/open-mic/harnessing-the-power-of-creativity-to-drive-results-for-marketers ; https://lbbonline.com/news/clear-channel-jcdecaux-and-posterscope-launch-dooh-research-the-moments-of-truth
- Radio/audio: https://killerspots.com/blog/how-to-write-a-radio-ad-script ; https://ads-web.spotify.com/en-AU/best-practices-guide/creative-audio-ads ; https://ads.spotify.com/en-GB/guide-to-creating-audio-ads/best-practices-for-digital-audio-ads ; https://www.westwoodone.com/?p=27607 ; https://radioink.com/2023/07/31/gary-begin-9-copywriting-tips-for-radio-spots-and-promos/
- Podcast: https://www.siriusxmmedia.com/insights/writing-host-read-podcast-ads-4-tips-for-success ; https://ads.spotify.com/en-US/news-and-insights/who-should-voice-your-podcast-ads/ ; https://www.acast.com/en-ca/news-and-insights/the-complete-guide-to-podcast-sponsorship-strategy-benefits-roi ; https://medium.com/right-side-up/how-to-write-effective-creative-for-podcast-advertising-e4ce44aa2caf
- TV scripts: https://www.masterclass.com/articles/how-to-write-a-tv-commercial-script ; https://boords.com/blog/how-to-write-a-tv-commercial-script ; https://truscribe.com/feeds/blog/writing-script-commercial
- Email: https://www.litmus.com/blog/the-anatomy-of-a-good-email ; https://knak.com/blog/email-preview-text/ ; https://www.activecampaign.com/glossary/subject-line-length ; https://www.listrak.com/blog/whats-the-deal-with-preheaders
- Landing pages: https://unbounce.com/landing-pages/why-your-landing-page-didnt-convert/ ; https://unbounce.com/?p=16878
- Direct mail: https://sofii.org/article/secrets-of-direct-mail-3-how-people-read-letters ; https://sofii.org/article/secrets-of-direct-mail-2-answering-the-right-questions-with-your-envelope ; https://www.chiefmarketer.com/p-s-i-love-you/
- Trade show: https://www.exhibitoronline.com/topics/article.asp?ID=1449 ; https://freeman.com/wp-content/uploads/2024/10/Freeman_Compelling-Exhibit-Graphics_FINAL.pdf ; https://insights.ges.com/us-exhibitor-roadmap/exhibit-booth-graphics
- Display banners: https://support.apple.com/guide/adguide/apd9c9243bfc/icloud ; https://www.seerinteractive.com/insights/display-ads-best-practices ; https://www.pmg.com/blog/how-to-create-killer-banner-ads
- Art direction: https://monocle.com/culture/volkswagen-ads-ddb/ ; https://designobserver.com/article.php?id=4657
- Accessibility: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html ; https://webaim.org/articles/contrast/
- Effectiveness: https://system1group.com/blog/binet-and-field-return-with-media-in-the-digital-age ; https://www.marketingweek.com/les-binet-brand-performance/ ; https://www.warc.com/newsandopinion/news/binet_and_field_whats_changed/39503 ; https://business.linkedin.com/it/it/advertise/resources/b2b-institute/b2b-research/trends/95-5-rule ; https://www.marketingweek.com/peter-weinberg-jon-lombardo-95-5-rule ; https://mi-3.com.au/10-05-2023/linkedin-global-cmo-something-something-ai-brand
- Wear-out: https://www.kantar.com/Inspiration/Brands/The-Wear-In-debate-is-wearing-us-out ; https://www.kantar.com/north-america/Inspiration/Advertising-Media/The-art-of-creating-ads-that-last ; https://advertisingweek.com/?p=43653
- Buying groups: https://www.gartner.com/en/newsroom/press-releases/2025-05-07-gartner-sales-survey-finds-74-percent-of-b2b-buyer-teams-demonstrate-unhealthy-conflict-during-the-decision-process ; https://ppc.land/buying-group/ ; https://www.computerweekly.com/microscope/news/366623625/Gartner-shines-light-on-B2B-buyer-challenges
- FTC: https://www.federalregister.gov/documents/2023/07/26/2023-14795/guides-concerning-the-use-of-endorsements-and-testimonials-in-advertising ; https://www.marketingdive.com/news/what-brands-should-know-ftc-updated-endorsement-guides/690427/ ; https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials ; https://alston.com/en/insights/publications/2024/10/ftc-issues-final-rule-on-fake-reviews-testimonials
- ASA/CAP: https://www.asa.org.uk/advice-online/types-of-claims-superlative.html ; https://www.asa.org.uk/Advice-Training-on-the-rules/Advice-Online-Database/Types-of-Claims-No-1.aspx ; https://www.asa.org.uk/advice-online/comparisons-identifiable-competitors.html ; https://www.asa.org.uk/news/a-quick-guide-to-comparative-advertising.html ; https://www.asa.org.uk/News-resources/Hot-Topics/Misleading-Advertising.aspx
- ASCI: https://www.ascionline.in/the-asci-code ; https://www.mondaq.com/india/advertising-marketing-branding/1622656/ ; https://www.khaitanco.com/sites/default/files/2026-10/Ergo_ASCI%20Guidelines%20on%20SGC%20Labelling_12%2010%202026.pdf ; https://law.asia/india-issues-guidelines-digital-media-ads-influencers/
- Transcreation: https://lokalise.com/blog/transcreation-vs-translation/ ; https://translated.com/resources/briefing-transcreation-project-creative-success ; https://smartling.com/blog/six-ways-transcreation-differs-from-translation

---

Part of copybro. Compilation and summaries Copyright © 2026 Tania Chakraborty. All rights reserved. Original works cited remain the property of their authors and publishers.

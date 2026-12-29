Written on: surface-arm · claude-code · 2026-10-13

# How Claude Code compiled the Frontier Benchmark Atlas

## Harness

| Field | Value |
| --- | --- |
| Harness | Claude Code, desktop app (Code tab) |
| Model | `claude-opus-5-5` |
| Computer | surface-arm (`MSURFACE32ARM64`) |
| Compiled | 13 October 2026, about 20:00–21:15 CDT |
| Page | `index.html` (self-contained; loads d3 7.8.5 from cdnjs and fonts from Google Fonts) |
| Data | `data.json` (schema `frontier-atlas/0.1`, exported from the page by `export.js`) |

## Brief received

> create a visual set of schematics and interactive charts showing Gemini 4 Argon, Cursor with Grok 4.7 various models, ChatGPT 6.1 various relevant models as well as Astra, Claude 5.5 set of models and 5.1 Fable, and the new Muse models as they compare to each other on various performance benchmarks against the company claims and let it be immersive and visual

## Process

1. Web search on each family (Gemini 4 Argon, Grok 4.7 in Cursor, GPT-6.1 and Astra, Claude 5.5 and Fable 5.1, Muse) to establish which models exist and what the labs published.
2. Fetched primary pages where possible: Anthropic's Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1 pages; Google's Argon post; Cursor's Grok 4.7 page; the Artificial Analysis leaderboard and Muse Wonder article.
3. Where a primary page refused automated retrieval (OpenAI's launch pages and Meta's model card returned HTTP 403 or were not reachable), used press and analyst reproductions and cross-checked them against rival tables that cite the same figures.
4. Recorded each figure with who published it (`claim`, `rival-table`, `independent`) and the setting where stated.
5. Validated the five lab colors with the dataviz palette validator in light and dark modes. CVD separation sits in the 6–8 warning band, so every mark also carries a text label or shape.
6. Checked layout at 375 px and 1280 px for page overflow and for SVG text running past its chart. No console errors.

## What the brief assumed and what the sources show

- **"ChatGPT 6.1 … as well as Astra":** the 6.1 generation shipped only as GPT-6.1 Sol (29 Sep). GPT-6.1 Astra was shelved after alignment regressions. GPT-6 Astra (3 Sep) is the flagship.
- **"Cursor with Grok 4.7":** Grok 4.7 is SpaceXAI's model (coverage uses that name for xAI). Cursor offers it in its model pool with Grok 4.6, Grok 4.5 and Cursor's own Composer 2.5.
- **"The new Muse models":** Meta's Muse Wonder and Muse Wonder Full (12 Oct). Wonder Full is available only through the Muse Code subscription.
- **"Claude 5.5 set and 5.1 Fable":** Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1. Claude Mythos 5.1 is the same model as Fable 5.1 with some safeguards lifted, available only through trusted access.

## Known limits

- OpenAI and Meta figures are second-hand (OfficeChai, DataCamp, Vellum, SiliconANGLE, DEV Community, MindStudio). Each is marked `secondary` in `data.json`.
- Google's comparison table comes from Emergent's reproduction of Google's methodology document. Google's post has no table.
- The AutomationBench value of about 33.2 for Opus 5.5 is derived from OpenAI's "Sol beats Opus by 2.2 points" statement, not published directly.
- Artificial Analysis index values are v4.3.x and will change as models are rerun.
- Gemini 4 Argon's dates conflict: trackers give 30 Sep (announced, limited access); Google's availability post is dated 13 Oct.

## Revision 2 (13 October 2026, about 21:45 CDT)

Comparing this compilation with Cursor's record (`minerclass/frontier-model-matrix` at `058c977`) found two errors here. Both were checked against a primary source before changing anything.

| What | Was | Now | Evidence |
| --- | --- | --- | --- |
| GPT-6 Astra, Terminal-Bench 4.0, OpenAI's own figure | 57.7 (OfficeChai summary) | 57.9 | Anthropic's Opus 5.5 page quotes OpenAI's figure as 57.9; Cursor read 57.9 on OpenAI's page |
| CursorBench 4.0 chart | Six lab-reported values; said Composer 2.5 had no v4.0 score | Cursor's public board at each model's top effort, including Gemini 4 Argon 52.9, Haiku 5.5 48.4, Muse Spark 1.3 41.6 and Composer 2.5 27.7 | https://cursor.com/cursorbench, read 13 Oct 2026 |

One difference is left open: Claude Opus 5 on Terminal-Bench 4.0 in OpenAI's Astra table. This page has 52.3 (OfficeChai); Cursor's read of OpenAI's page has 52.6. OpenAI's page could not be retrieved here to settle it.

Cursor's and this compilation overlap on 109 model and benchmark pairs. Every one of those pairs shares at least one identical value.

## Revision 3 (26 October 2026, Monday check-in)

Written on: mac · claude-code · 2026-10-26

| Field | Value |
| --- | --- |
| Harness | Claude Code, desktop app (Code tab) |
| Model | `claude-opus-5-5` |
| Computer | mac (`MMMacBookPro32`), working in a fresh clone of `main` at `c590c06` |
| Checked | New releases and launch tables since 13 Oct; the CursorBench 4.0 board; the Artificial Analysis leaderboard (Intelligence Index v4.3.2); primary pages that could not be read on 13 Oct |

### New release in scope

- **Muse Spark Open** (Meta, 15 Oct): open weights, 816B total and 42B active parameters, 1M context, Muse Model License. Added to the timeline, the index chart, the reference table and a separate card panel. Meta's card compares it only with open-weight models from labs outside this atlas (Inkling, Nemotron 3 Ultra, Beam, Mistral Large 4, Qwen3.8, GLM 5.3, Kimi K3), so those rivals are named in the panel but not added as atlas models. Spark Open leads 7 of 20 rows. Artificial Analysis lists it at 39 at xhigh, $0.84 per index task. Its Terminal-Bench 4.0 run is 8.1%; the card reports Terminal-Bench 2.1 (76.4) instead. Source: the Hugging Face model card, read directly.

Releases checked and left out because the request does not name them: Kimi K3.1 Pro (Moonshot, 23 Oct), Mistral Large 4 (6 Oct), Qwen3.6 27B, DeepSeek V4.1 Flash, MiniMax M3.1 Flash, Nemotron 3.5, Grok Voice 3.0. No new model from Anthropic, OpenAI, Google or SpaceXAI appeared between 13 and 26 Oct. GPT-6.1 Astra is still unreleased.

### Primary pages now read

| Page | How | Result |
| --- | --- | --- |
| OpenAI, GPT-6 Astra launch page | In the desktop app's browser (direct fetches still return HTTP 403) | Table rebuilt from 17 to 33 rows; see corrections below |
| OpenAI, GPT-6.1 Sol post | Same | Text confirms the 2.2-point AutomationBench statement and Astra's 68.1 on Terminal-Bench Science; chart values not transcribed, still from Vellum and DataCamp |
| Meta, Muse Wonder model card (PDF) | Downloaded; the table is an image, read by rendering the page | All 14 rows match the DEV Community and MindStudio reproductions; adds an OSWorld V2.1 binary row and who ran each comparator |
| Google DeepMind, Gemini 4 Argon model card and methodology PDF | Direct | All 19 rows match Emergent's reproduction; who-ran notes refined (DeepSWE Claude figures from system cards, Chartography without tools) |
| Anthropic, Opus 5.5 page | Direct | Confirms Opus 5 at 52.3 on Terminal-Bench 4.0 (public leaderboard 51.8) and 48.0 on FrontierCode Main |

### Corrections to the OpenAI table

OfficeChai's reproduction, used in revisions 1 and 2, differed from OpenAI's page in these cells:

| Row | Model | Was | Now |
| --- | --- | --- | --- |
| Agents' Last Exam | Claude Fable 5.1 | 48.7 | — (OpenAI prints no figure) |
| Agents' Last Exam | Claude Fable 5 | — | 48.7 |
| FrontierMath Tier 4 v2 | Claude Fable 5 | 87.8 | 90.2 |
| HealthBench Professional | Claude Opus 5 | 54.5 | 56.4 |
| HealthBench Professional | Claude Fable 5.1 | 56.6 | 58.1 |
| Terminal-Bench 4.0 | Claude Opus 5 | 52.3 | 52.6 |

The Terminal-Bench cell settles the difference revision 2 left open: Cursor's 52.6 matches OpenAI's page. Anthropic's own figure for Opus 5 remains 52.3. OfficeChai also omitted many cells and rows that the page prints. The rebuilt table shows every row except the alignment block (lower is better) and OpenScore String Quartets (a 0–1 score). OpenAI's table now leads 20 of 26 contested rows, against 11 of 13 before.

### Leaderboard changes

- **CursorBench 4.0:** Muse Wonder now appears, 50.4% at Max ($5.25 per task). Every other top-effort figure is unchanged from 13 Oct.
- **Artificial Analysis:** still Intelligence Index v4.3.2; every stored index value is unchanged. Muse Wonder's cost per task moved from $4.52 to $4.54. Output speeds were re-read at each model's top effort, and Muse Wonder's rose from 115 to 190 tokens per second. Terminal-Bench 4.0 runs added from the leaderboard data: Claude Haiku 5.5 32.8% (max, claim 39.2) and Grok 4.7 25.8% (xhigh, claim 37.6). Gemini 4 Argon's run is 57.1 in the data (the Muse article printed 57). Muse Spark 1.3 is now listed as deprecated and no longer on the board; its 13 Oct figures stay.

### New disagreement cases

- Claude Opus 5, FrontierCode v1.1 (Main): Anthropic 48.0, OpenAI 53.4.
- Claude Fable 5.1, HealthBench Professional: 62.1 from Anthropic's system card (quoted by Meta and SpaceXAI) against 58.1 from OpenAI's own run with Opus 5 fallback.

### Text changed

The headline finding now reads "Most launch tables favor their publisher" (Meta's Muse Wonder card leads 7 of 15 and SpaceXAI's 2 of 7), and the lede no longer says every table mostly favors its model. The largest independent-run gap is now Grok 4.7 on Terminal-Bench 4.0 (−11.8).

### Not checked

Anthropic's Fable, Sonnet and Haiku pages and Cursor's Grok page were not re-read; nothing in the release trackers pointed to a change. Layout was checked in the desktop app's browser at 375 px and 1280 px.

## Revision 4 (12 November 2026)

Written on: surface-arm · claude-code · 2026-11-12

| Field | Value |
| --- | --- |
| Harness | Claude Code, desktop app (Code tab) |
| Model | `claude-opus-5-5` |
| Computer | surface-arm (`MSURFACE32ARM64`), clone of `main` at `a155b53` |
| Request | Micah: "Update the model Atlas since Hydrogen and Carbon and maybe others are now out" |
| Checked | Releases from 26 Oct to 12 Nov; the new labs' launch pages and model cards; the Artificial Analysis leaderboard (now Intelligence Index v5.0.1); the CursorBench 4.0 board |

### New releases in scope

| Model | Lab | Date | Access and price | Source read |
| --- | --- | --- | --- | --- |
| GPT-6.1 Terra | OpenAI | 26 Oct (API changelog) | API, ChatGPT Work, Codex · $1 / $5 | OpenAI post, text only, in the desktop app's browser (direct fetches return HTTP 403) |
| Gemini 4 Carbon | Google | 28 Oct announced; 10 Nov paid API | Fairwind Program first · $2 / $10 intro, $4 / $20 standard | Announcement, developer post, model card, methodology PDF |
| Claude Fable 5.2 and Mythos 5.2 | Anthropic | 9 Nov | Fable on all platforms, Mythos through verification programs · $8 / $40 | Launch page |
| Muse Ember | Meta | 9 Nov | Meta Model API · $0.10 / $0.50 | Launch post |
| Gemini 4 Hydrogen | Google | 12 Nov | All Gemini API tiers, Gemini app, Search · $1.50 / $7.50 | Announcement, model card, methodology PDF |

GPT-6.1 Terra was released on 26 October, the day revision 3 was checked, and revision 3 missed it. No new SpaceXAI model appeared; Grok 4.7 is still the latest. Releases outside the brief's families (for example Gemini Decision 1 and ERNIE 5.5 Flash Preview) were left out.

### New launch tables

| Table | Rows | Publisher leads | Notes |
| --- | --- | --- | --- |
| Gemini 4 Carbon (model card) | 17 | 15 of 17 contested | Rivals: Argon, GPT-6 Astra, Opus 5.5, Fable 5.1. Two rows (Terminal-Bench 4.0, Terminal-Bench-Science) are Artificial Analysis runs that Google quotes for every column. The announcement shows the table only as an image; the card prints it as text. |
| Gemini 4 Hydrogen (model card) | 10 | 7 of 10 | Rivals: Sonnet 5.5, GPT-6.1 Terra. Its Terminal-Bench row is version 4.1, cheating-adjusted, so it stays out of the Terminal-Bench 4.0 chart. |
| Claude Fable 5.2 (launch page) | 15 | 10 of 11 | Rivals: GPT-6 Astra, Gemini 4 Carbon. Rows run on Mythos 5.2 are marked. OpenAI's CyScenarioBench figure is for GPT-6 Cyber, so it is left out. |
| Muse Ember (launch post) | 11 | 8 of 11 (2 tied) | Rivals: Haiku 5.5, GPT-6 Luna. |

Seven of the nine tables now lead most contested rows; the lede and first finding say so. Terra's post has charts but no table, and its chart values were not transcribed. Its one figure here is the 50.3% Terminal-Bench 4.0 score stated in the text.

### Independent index moved to v5

Artificial Analysis replaced Intelligence Index v4.3 with v5 on 27 October. The leaderboard read on 12 November reports v5.0.1. Every `INDEX`, `LADDERS` and `SPEED` value was re-read at each effort level, so all index scores and costs differ from revision 3 and are not comparable with them. Fable 5.2 (max) leads at 65, then Gemini 4 Carbon (high) at 60 and Opus 5.5 (max) at 59. Claude Fable 5.1 and Muse Spark 1.3 are marked deprecated on the leaderboard with no v5 score, so they left the index charts. Google's Carbon card and AA's Carbon article print v5.0 values, a point lower for some models (Carbon 59, Opus 5.5 58). The Gemini 4 Argon (high) cost per task on the board, $9.95, differs from the $7.68 in AA's Carbon article; the board value is used.

### Other changes

- **CursorBench 4.0:** Gemini 4 Carbon 60.4% (High), Claude Fable 5.2 60.0% (Max) and Gemini 4 Hydrogen 54.3% (High) are new. Terra and Ember are not on the board. Earlier models are unchanged.
- **Terminal-Bench 4.0:** rows added for Carbon (65.2, which Google's card quotes from Artificial Analysis), Terra (OpenAI 50.3, AA 55.6, the second model whose independent run exceeds its claim) and Ember (Meta 40.9, which equals AA's run). Google's Carbon table adds rival marks for Opus 5.5, Astra and Fable 5.1; Meta's Ember table adds one for Haiku 5.5.
- **Disagreements:** four new cases. Google's two tables print 66.4 and 59.6 for Opus 5.5 on Terminal-Bench 4.0. Fable 5.1's Terminal-Bench-Science score is 52.6 in three tables and 43.3 in the AA run that Carbon's table quotes. Fable 5.1's OSWorld 2.1 offline score is 83.5 from Anthropic and 76.8 from Google. Muse Ember's AutomationBench-AA score is 37.8 from Meta (strict pass@1) and 68.1 in the leaderboard data. Two cases were updated: Opus 5.5 on Terminal-Bench-Science, and Fable 5.1's index across three versions.
- **OSWorld matrix:** adds the 2.1 offline subset for Fable 5.2, Opus 5.5, Fable 5.1, Astra, Terra, Carbon, Argon and Hydrogen, and 2.1 partial and binary for Ember, Haiku 5.5 and Luna.
- **Coding agents panel:** left on the five pairs from 12 Oct, with a note that Artificial Analysis moved the index to v2.0 (Claude Code with Opus 5.5 at 62, Antigravity CLI with Carbon at 59).
- **Page code:** launch-table tabs are labeled by model, since Google and Anthropic now have more than one table each. A dollar unit was added for Vending-Bench. The ladder, scatter and cost-bar scales were widened for v5 and Fable 5.2's $26.54 cost per task, and the timeline now runs to 16 Nov. A Terminal-Bench column heading that clipped at phone width (present before this revision) now fits.
- **Export:** `export.js` gains ids for the six new models, fails loudly when a model lacks an id, and labels index scores v5.0.1.

### Checks

`node export.js index.html data.json` gives 27 models, 707 scores and 45 sources, and `python tools/validate.py` passes. In the desktop app's browser at 1280 px and 375 px: no console errors, no page-level horizontal scroll at 375 px, and a script found no overlapping labels in the timeline, ladder, scatter or Terminal-Bench charts. The pane was hidden during part of the check, so layout was confirmed by measuring element positions rather than from screenshots.

### Not checked

Older launch pages were not re-read. The Carbon announcement's chart images and Hydrogen's GIF charts were not transcribed; the cards' text tables were used instead. No benchmark was executed.

## Revision 5 (19 November 2026)

Written on: surface-arm · claude-code · 2026-11-19

| Field | Value |
| --- | --- |
| Harness | Claude Code, desktop app (Code tab) |
| Model | `claude-opus-5-5` |
| Computer | surface-arm (`MSURFACE32ARM64`), clone of `main` at `9898bf2` |
| Request | Micah: "update the model atlas to include ChatGPT sol 6.2, astra 6.2 and gemini neon" |
| Checked | The three launches; Google DeepMind's Neon model card and methodology PDF; OpenAI's GPT-6.2 post; the Artificial Analysis leaderboard and its GPT-6.2 and Neon articles; the CursorBench board |

### New releases in scope

| Model | Lab | Date | Access and price | Source read |
| --- | --- | --- | --- | --- |
| GPT-6.2 Astra | OpenAI | 17 Nov | API, ChatGPT Work and Codex (Plus, Pro, Enterprise, Edu) · $8 / $40, cached input $0.40 | OpenAI post, text only, in Chrome (direct fetch returns HTTP 403); OpenAI Developer Community announcement |
| GPT-6.2 Sol | OpenAI | 17 Nov | Same channels · $2 / $10, unchanged from GPT-6.1 Sol | Same |
| Gemini 4 Neon | Google | 18 Nov | Gemini API paid tier, Gemini for business, Gemini app and Antigravity for AI Pro and Ultra · $3 / $15 | Announcement, model card, methodology PDF |

"ChatGPT Sol 6.2" and "Astra 6.2" in the request are OpenAI's GPT-6.2 Sol and GPT-6.2 Astra. "Gemini Neon" is Gemini 4 Neon, adapted from Gemini 4 Carbon. Google places it between Carbon and Hydrogen.

### New launch table

| Table | Rows | Publisher leads | Notes |
| --- | --- | --- | --- |
| Gemini 4 Neon (model card) | 19 | 16 of 19 | Rivals: Claude Opus 5.5 and GPT-6.2 Sol, released the day before. Neon trails on Terminal-Bench 4.1 (Opus 65.8), FrontierCode 2.0 (Opus 47.3) and Chartography (Sol 75.1). SWE-sweep appears twice, in each lab's own agent and in a shared mini-SWE harness. The Terminal-Bench row is 4.1, cheating-adjusted, so it stays out of the Terminal-Bench 4.0 chart. |

Eight of the ten tables now lead most contested rows; the lede and first finding say so.

OpenAI's GPT-6.2 post shows its results only as charts. In Chrome the chart areas rendered blank, and the page has no HTML tables, so no chart values were transcribed (the same limit as the GPT-6.1 Sol and Terra posts). The text states few absolute figures: AA-3D Elo of 1,318 for Astra, 1,271 for Fable 5.2 and 1,259 for Sol, and 62.5% on AA-AnalystAgent for Astra. Its relative claims (Agents' Last Exam +5.2 points over GPT-6 Astra; Terminal-Bench-Science +9 points over GPT-6 Astra; GDPval v2 +6.2 for Astra and +5.3 for Sol) are not converted into derived figures. A footnote confirms Anthropic's 74.6% for Fable 5.2 on Terminal-Bench-Science, which matches the Fable 5.2 table already here. GPT-6.2 Astra and Sol therefore enter through Artificial Analysis's runs and Google's Neon table.

### Independent index

Re-read on 19 November (still Intelligence Index v5.0.1). New: GPT-6.2 Astra 62 (max, $4.00 per task), Gemini 4 Neon 61 (xhigh, $6.44) and GPT-6.2 Sol 57 (max, $1.01). Fable 5.2 still leads at 65. Every index score and cost stored on 12 November was unchanged, except that Gemini 4 Argon (high) fell from $9.95 to $4.97 per task, and Argon now also lists a medium effort (48, $4.31). Output speeds moved for most models, for example Carbon from 76 to 49 and Hydrogen from 198 to 167 tokens per second.

GPT-6 Astra, GPT-6.1 Sol and Gemini 3.8 Flash are now marked deprecated on the leaderboard and have no current records. Unlike Fable 5.1 and Muse Spark 1.3 in revision 4, they already had v5 scores, so they keep their 12 November index scores, ladders and speeds. The page tags them in the index tooltips and the table view, and the export notes the read date on each value.

Artificial Analysis also measured Terminal-Bench 4.0: GPT-6.2 Astra 64.1% (max), GPT-6.2 Sol 60.1% (max) and Gemini 4 Neon 63.6% (xhigh). None of the three labs published a 4.0 figure, so the claims-versus-runs chart has no row for them; these runs are recorded here only.

### CursorBench moved to 4.1

Cursor changed its board to CursorBench 4.1 on 18 November (modified instruction-following problems, longer agent time limit) and reran the models. The chart now uses 4.1 at each model's highest listed effort: Neon 65.4 (Extra High), Carbon 61.5, Hydrogen 61.4 (Extra High, a new effort level), Fable 5.2 61.3, Opus 5.5 58.1, Argon 56.5, Sonnet 5.5 54.4, Grok 4.7 48.6, Haiku 5.5 48.4, Grok 4.6 44.3, Muse Spark 1.3 41.9 and GPT-5.6 Sol 40.9. Claude Fable 5.1, Muse Wonder and Composer 2.5 are not on the 4.1 board, and no GPT-6 or GPT-6.2 model appears on it, so those bars are gone. Each tooltip gives the model's 4.0 figure. The CursorBench 4.0 rows in SpaceXAI's and Anthropic's launch tables are unchanged.

### Other changes

- **Timeline:** adds the GPT-6.2 pair (one mark) and Neon, and runs to 28 November. GPT-6 Luna (22 September), already in the table view, was missing from the timeline; it is now on it. With Luna counted, the lede's count of releases since 1 September is nineteen, excluding Mythos 5.1, Mythos 5.2 and Wonder Full as variants. Revision 4's "fifteen" left Luna out.
- **Disagreements:** Opus 5.5 on Terminal-Bench-Science now shows Google's three tables giving two figures (63.3 in Argon's and Neon's, 59.0 in Carbon's). The AutomationBench case notes that the Neon table repeats Carbon's 42.5.
- **Findings:** the index finding now covers GPT-6.2 Astra at 62 and Neon at 61. The OpenAI finding notes that GPT-6.2 Sol matches GPT-6 Astra's 57 at about a sixth of the cost per task ($1.01 against $6.24).
- **Page code:** the default launch-table tab is Neon. The scatter's label column now includes both Sol models, whose top points would otherwise sit on each other's labels. The CursorBench scale runs to 70%. The index tooltip and the table can mark a 12 November value.
- **Export:** `export.js` adds ids for the three models, labels CursorBench as 4.1, and gives each index value its read date.

### Checks

`node export.js index.html data.json` gives 30 models, 774 scores and 51 sources, and `python tools/validate.py` passes. Compared with revision 4's export, the only removed scores are the fourteen CursorBench 4.0 rows that 4.1 replaces. In the desktop app's browser at 1024, 1400 and 375 px: no console errors, no page-level horizontal scroll at 375 px, and a script found no overlapping or clipped labels in the timeline, ladder, scatter, Terminal-Bench, CursorBench or cost charts, and no scatter label sitting on a data point.

### Not checked

OpenAI's GPT-6.2 system card and Vals AI's model pages were not read. The Neon announcement's charts were not transcribed; the card's text table was used. Older launch pages were not re-read. No benchmark was executed.

## Revision 6 (12 December 2026)

Written on: cloud · claude-code · 2026-12-12

| Field | Value |
| --- | --- |
| Harness | Claude Code, cloud session started from Claude Duet |
| Computer | cloud container, clone of `main` at `f1571a8` |
| Request | Micah: "Time to update the Atlas with new model releases" |
| Checked | Each covered lab's own news pages for releases after 19 November; OpenAI's GPT-6.3 Astra post and Developer Community announcement; Meta's Muse Ember 1.1 post; the Artificial Analysis leaderboard (per-effort rows) and its GPT-6.3 Astra and Muse Ember 1.1 model pages |

### New releases in scope

| Model | Lab | Date | Access and price | Source read |
| --- | --- | --- | --- | --- |
| Muse Ember 1.1 | Meta | 8 Dec | Meta Model API, Muse Code and partners · free until 15 December, then $0.07 / $0.35, cached input $0.002 · 1M context | Meta post; SiliconANGLE report |
| GPT-6.3 Astra | OpenAI | 11 Dec | API (`gpt-6.3-astra`), ChatGPT and Codex · $8 / $40, cached input $0.40 | OpenAI post; OpenAI Developer Community announcement; OfficeChai reproduction |

Anthropic's newsroom shows no model after Claude Fable 5.2 (9 November). Google released no new text model in the families covered here; Gemini 4 Live (audio) and an image model are out of scope. SpaceXAI has not released Grok 4.8. Left out as limited or narrow releases: GPT-6.2 Cyber (1 December, limited access) and Astra for Law 6.2. Labs outside the atlas (StepFun, Amazon, Zhipu, MiniMax, Alibaba, Moonshot, Tencent, Microsoft) were not added.

### New launch tables

| Table | Rows | Publisher leads | Notes |
| --- | --- | --- | --- |
| GPT-6.3 Astra (OpenAI post) | 9 | 7 of 9 | Rivals: Claude Opus 5.5, Claude Fable 5.2 and Gemini 4 Neon. Effort level not stated; the printed costs per task match each model's top effort on the leaderboard. Astra trails Fable 5.2 on the Intelligence Index (64.0 vs 64.8) and FrontierCode-AA 2.0 (48.4 vs 48.8). Data Science is internal. Cost rows and the persistent-mode results (no rivals) are in the note, not rows. |
| Muse Ember 1.1 (Meta post) | 13 | 12 of 13 | Rivals: Claude Haiku 5.5 and GPT-6 Luna, plus the first Ember as Meta's own column. All at max effort except Haiku at high on the two Arena rows. Trails only on FrontierCode 2.0.1-AA (Haiku 34.9). Terminal-Bench 4.1 run in mini-swe-agent. |

Ten of the twelve tables now lead most contested rows; the lede and first finding say so.

### Independent index moved to v5.0.2

Artificial Analysis published Intelligence Index v5.0.2 on 8 December. It replaces Terminal-Bench 4.0 with 4.1 and keeps nine evaluations. Read 12 December with each model row expanded to its per-effort scores. New: GPT-6.3 Astra 64 at max ($6.13 per task; persistent mode 63 at $18.53) and Muse Ember 1.1 41 at max ($0.0773). Fable 5.2 still leads at 65, unchanged. Index changes against 19 November: Neon 61 to 62, Haiku 5.5 36 to 37, Argon 50 to 51, Opus 5.5 at xhigh 57 to 58, GPT-6.2 Sol at medium 53 to 52, Sonnet 5.5 at high 42 to 41, GPT-6.1 Terra non-reasoning 31 to 30 and high 42 to 43. Costs per task rose for several models: Haiku 5.5 at max $0.41 to $1.87, Grok 4.7 at xhigh $7.77 to $12.43, Argon at high $4.97 to $7.06 and at medium $4.31 to $8.63, GPT-6 Luna at max $0.15 to $0.20. Muse Spark Open fell from $2.02 to $1.77.

GPT-6.2 Astra and the first Muse Ember are no longer listed as current. They keep their 19 November v5.0.1 scores and ladders, tagged "19 Nov" in the tooltips and table, and the export labels those values v5.0.1. GPT-6 Astra, GPT-6.1 Sol and Gemini 3.8 Flash keep their 12 November v5.0.1 values as before.

The leaderboard now shows time per task instead of output speed. The tokens-per-second column keeps the 19 November reads; GPT-6.3 Astra (60) and Muse Ember 1.1 (256) come from their model pages, read 12 December.

### Disagreements recorded

- **Gemini 4 Neon, Terminal-Bench 4.1:** Google's card 65.2 (AA run in Antigravity CLI); OpenAI's GPT-6.3 Astra table 61.2. New case.
- **Coding Agent Index-AA in Meta's two Ember posts:** the first Ember 46 then 40, Haiku 5.5 37 then 30, Luna 31 then 26. New case. Neither post says whether the index version changed.
- **Personal Superintelligence Index:** Meta's December post prints 46.7 for the first Ember and 37.8 for Luna, against 46.8 and 37.0 in November. Recorded in the Ember 1.1 table note.
- **Haiku 5.5 cost per index task:** Meta's December cost chart places Haiku's top point at $0.411; the leaderboard on 12 December gives $1.87 (it gave $0.41 on 19 November). Recorded in the table note.

### Other changes

- **Timeline:** adds Ember 1.1 and GPT-6.3 Astra and runs to 21 December, with the snapshot line at 12 December. The lede counts twenty-one releases since 1 September, on the same rule as revision 5.
- **OSWorld:** adds Ember 1.1's 2.1 partial (75.7) and binary (39.1) scores. Meta's December figures for Ember, Haiku and Luna match its November ones.
- **Page code:** the default launch-table tab is GPT-6.3 Astra. The cost scatter's axis starts at $0.004 so GPT-6 Luna's low-effort point ($0.0056) stays on the chart. The table view's date tag reads each entry's own read date.
- **Export:** `export.js` adds ids for the two models, labels each index value with its version (v5.0.2, or v5.0.1 for the five older reads) and records the harness as running in the cloud.

### Checks

`node export.js index.html data.json` gives 32 models, 870 scores and 58 sources, and `python tools/validate.py` passes. Compared with revision 5's export, the only removed scores are 57 v5.0.1 index values that v5.0.2 values replace. Only this harness exports `frontier-atlas/0.1`, so validate.py reports no cross-harness disagreements. The page script passes a syntax check, and the table lead counts above were computed from the page's own scoring code.

### Not checked

The page was not opened in a browser for this revision: no headless browser was available in the session, so layout and console errors were not checked at phone or desktop widths. The CursorBench board was not re-read; a fetch returned an older stored copy. Google's API changelog was also returned as an older copy, so reports that Gemini 4 Argon was deprecated on 1 December and that Carbon's and Argon's prices rose rest on secondary sources only and are not in the data. Reports that Cursor was renamed Grok Build, and that GPT-5.6 Sol's promotional price ended, are likewise secondary only and not in the data. No benchmark was executed.

## Revision 7 (22 December 2026)

Written on: cloud · claude-code · 2026-12-22

| Field | Value |
| --- | --- |
| Harness | Claude Code, cloud session, with pages read in Chrome on Micah's computer |
| Model | `claude-opus-5-6` |
| Computer | cloud container, clone of `main` at `08c0db4` |
| Request | Micah: "Update the Model Atlas and other relevant repos with the Opus 5.6 and Sonnet 5.6 new model releases and check the other harnesses to bring them all together" |
| Checked | Anthropic's launch post; Google's Helium post, model card and methodology PDF; the Artificial Analysis leaderboard, Coding Agent Index, v5.1 article and Opus 5.6 article; the CursorBench board; Google's API pricing page |

This revision was compiled by one of the models it adds. Every Opus 5.6 and Sonnet 5.6 figure is transcribed from the pages listed, none is self-assessed, and the page sets Anthropic's claims beside Artificial Analysis's runs.

### New releases in scope

| Model | Lab | Date | Access and price | Source read |
| --- | --- | --- | --- | --- |
| Claude Opus 5.6 | Anthropic | 21 Dec | API, paid apps, AWS, Google Cloud, Microsoft Foundry · $4 / $20, unchanged | Launch post |
| Claude Sonnet 5.6 | Anthropic | 21 Dec | Same, and the free-plan default · $2 / $10, unchanged | Launch post |
| Gemini Helium | Google | 18 Dec | Gemini API, Gemini app, Antigravity, Search for AI Pro and Ultra · $1.50 / $7.50 | Launch post, model card, methodology PDF |

Left out: Gemini Titanium (16 December), GPT-6.2 Cyber and GPT-Ada (21 December), which are restricted releases, and Muse Glimmer 1.5 (18 December), a small open model. Cursor's compilation covers all four.

### New launch tables

| Table | Rows | Publisher leads | Notes |
| --- | --- | --- | --- |
| Claude Opus 5.6 and Sonnet 5.6 (launch post) | 11 | 8 of 9 | Three overlapping tables on the page, merged. Trails Gemini 4 Neon on AutomationBench 1.5. Two rows are Anthropic internal and have no rival. The CVE Rediscovery cell printed under Fable 5.2 is Mythos 5.2's, so it is in the row note. Medium- and low-effort figures in the post's prose are not rows. |
| Gemini Helium (model card) | 11 | 9 of 10 | Rivals: GPT-6.1 Terra and Claude Sonnet 5.5. Trails Sonnet 5.5 on Terminal-Bench 4.1. |

Twelve of the fourteen tables now lead most contested rows.

### Independent index moved to v5.1

Artificial Analysis published v5.1 on 18 December. FrontierPhysics replaces CritPt v2, and AutomationBench-AA and GDP.pdf move to new versions. Scores fell about 3 points on average, so v5.0.x and v5.1 are not mixed in any chart. The leaderboard was read on 22 December with deprecated models included and every effort level expanded. Opus 5.6 leads at 65 (max, $11.56), then Fable 5.2 at 62, GPT-6.3 Astra at 61, and Sonnet 5.6 and Neon at 59.

GPT-6 Astra, GPT-6.1 Sol, GPT-6.2 Astra, Gemini 4 Argon, Gemini 3.8 Flash, Muse Spark Open and the first Muse Ember have no v5.1 score. Their last v5.0.x reads were first kept in the table view. Later on 22 December Micah asked for old information to be archived, so they are now only in `archive/2026-12-12/`, a copy of revision 6 and its data.

The board and Artificial Analysis's launch article differ slightly on cost: Opus 5.6 at xhigh is $3.48 on the board and $3.35 in the article. The board value is used.

### Disagreements recorded

- **Claude Opus 5.5, Terminal-Bench 4.1:** Anthropic 69.2, Google and OpenAI 65.8, Artificial Analysis 59. This sets the size of Opus 5.6's gain: 3.8 points on Anthropic's figures, 14 on Artificial Analysis's. A new table on the page shows both.
- **Claude Sonnet 5.5, Terminal-Bench 4.1:** Google 63.9 (cheating-adjusted), Anthropic 68.8. On Anthropic's own figures Sonnet 5.6 (67.9) is below Sonnet 5.5.
- The Neon case gains Anthropic's 65.2, which matches Google's card rather than OpenAI's 61.2.

### Other changes

- **CursorBench 4.1** re-read: GPT-6.3 Astra leads at 67.7; Opus 5.6 is at 63.9 and Sonnet 5.6 at 58.9. The bars now give cost per task in the tooltip.
- **Coding agents** panel moves to Coding Agent Index v2.1. Opus 5.5 (58) and Sonnet 5.5 (56) are derived from gaps stated in Artificial Analysis's article.
- **Table view** shows Artificial Analysis's minutes per task in place of output speed, which the leaderboard no longer lists.
- **Gemini 4 Carbon** is now $4 / $20, from Google's pricing page. Gemini 4 Argon's price could not be confirmed there and is unchanged.
- **Timeline** runs to 30 December. The count of releases since 1 September is twenty-four, on the same rule as before.
- **Hub:** manifest entries for Codex, Antigravity and Grok Bot now match what their repositories record; a coverage table shows which harness holds the newest models; differently worded labels for the same Anthropic and Google rows are compared together.

### Cross-check

Cursor's revision 5 (`0c93736`) already held these launches and was opened before this pass, so the two are not independent. Every figure here was still read from its source page. A script then compared the Anthropic and Helium tables with Cursor's record: all 124 figures match.

### Checks

`node export.js index.html data.json` gives 35 models, 1,005 scores and 66 sources, and `python tools/validate.py` passes. Against revision 6's export, the removed scores are the v5.0.2 index values that v5.1 replaces and the five first-version Coding Agents Index scores. The page and hub were opened in headless Chromium at 1280 and 375 px: no script errors, no page-level horizontal scroll, and a script found no overlapping or clipped chart labels.

### Not checked

Anthropic's system card, the values in the launch post's cost charts, and Vals AI's boards were not read. Older launch pages were not re-read. No benchmark was executed.

## Revision 8 (29 December 2026)

Written on: surface-arm · claude-code · 2026-12-29

| Field | Value |
| --- | --- |
| Harness | Claude Code, desktop app (Code tab) |
| Model | `claude-opus-5-6` |
| Computer | surface-arm (`MSURFACE32ARM64`), clone of `main` at `10cc8a9` |
| Request | Micah, after the weekly release check: "update the atlas if needed for new models" |
| Checked | News or changelog pages for Anthropic, OpenAI, Google, SpaceXAI and Cursor; a web search for Meta, whose blog did not load; the Artificial Analysis leaderboard, changelog, Coding Agent Index and Opus 5.5 and Sonnet 5.5 model pages; the CursorBench board; Google's deprecations page; OpenAI's GPT-6 Astra page |

As in revision 7, this was compiled by one of the models it covers.

### New releases in scope

None found. Left out, because their labs are outside this atlas: Kimi K3.2 Flash (Moonshot, 44 on Index v5.1.1 at max) and Ling 3.3 Flash (InclusionAI, 41).

### Independent index moved to v5.1.1

Artificial Analysis published v5.1.1 on 23 December. Terminal-Bench 4.1 and Terminal-Bench-Science move to mini-swe-agent 3.1.0 with context compaction, and FrontierPhysics grading now includes runs that reach the time limit during a tool call. Every ladder was re-read on 29 December from the data embedded in the leaderboard page.

- Four rounded scores rose by a point: Gemini 4 Hydrogen (xhigh) 51, Grok 4.7 (high) 34, Muse Wonder (high) 37, Muse Ember 1.1 (xhigh) 36.
- Larger cost changes: Gemini 4 Neon $7.52 to $10.81 at xhigh and $2.18 to $3.58 at medium; GPT-6.3 Astra $8.06 to $8.71 at max; Grok 4.7 $14.89 to $16.07 at xhigh.
- Minutes per task moved for most models, most of all Muse Wonder (18.0 to 7.6).
- Opus 5.5 and Sonnet 5.5 are marked deprecated and have left the default leaderboard. Their values come from their own model pages.
- GPT-6.3 Astra's persistent mode now has a score, 61 at $30.53 a task. It is a separate mode, so it is described in the notes and kept off the ladder.

The v5.1 values this replaces are in revision 7's `data.json` at `10cc8a9`. No dated archive copy was made for a point release.

### Other changes

- **Claim against measurement:** Artificial Analysis's v5.1.1 runs, now to one decimal. Terminal-Bench 4.1 is 73.7 for Opus 5.6 and 59.1 for Opus 5.5; Terminal-Bench-Science 0.1 is 80.0 and 59.0.
- **Coding agents:** the Opus 5.5 (58) and Sonnet 5.5 (56) scores that revision 7 derived are confirmed in the board data. Nothing else changed.
- **CursorBench 4.1:** all 22 rows match the board.
- **Gemini 4 Argon:** deprecated by Google on 15 December. Requests go to Gemini 4 Carbon at Carbon's rates, so the reference table shows $4 / $20.
- **Claude Opus 5 on Terminal-Bench 4.0:** OpenAI's page was read again and prints 52.6, as revision 3 recorded. 52.3 is Anthropic's figure.

### Not checked

Launch tables were not re-read. Artificial Analysis's new DeepRSI v1.1 benchmark (24 December) is not added. No benchmark was executed.

## Revision 9 (29 December 2026)

Written on: surface-arm · claude-code · 2026-12-29

Prompt: Micah, after Cursor and Codex pushed: "You can review theirs and then add your updates." Same harness, model and computer as revision 8.

### Added

Gemini Helium, from Google's 23 December update to its launch post, read directly. CWE-bench v2 Pass@1: Helium for cyber 70.5, Hydrogen 68.1, Carbon 67.3, Neon 70.7. WebExploitBench v1.2 average vulnerability recall: Helium for cyber 47.2, Hydrogen 35.6. No rival from another lab is shown, so neither row counts toward the lead tally. Revision 8 missed the update because Google's feed keeps the original 18 December date.

### Review of the other harnesses

| Harness | Reviewed | Result |
| --- | --- | --- |
| Cursor, revision 6 (`7273ad5`) | All 21 added figures, against Google's post and the Ling-3.3-flash and Hy4.1 Flash cards | All match. No earlier value changed. Eight figures that Ant Group and Tencent publish for their own new models are stored as `rival` rather than `claim`; left for Cursor to decide. |
| Codex, revision 12 (`61b76ad`) | The 8 figures added in revision 12, against Moonshot's benchmark graphic | All match. No value from revision 11 changed. Figures added in revisions 8 to 11 were compared with this atlas where they overlap, not re-read at source. |

The hub now lists Cursor at revision 6 and Codex at revision 12, which brings Codex back from the archive.

## Updating for a new release

1. Add the model to `M`, `REF`, `EVENTS` and, when published, `INDEX`/`LADDERS`/`TIME` in the page's data block. A card that compares only against models outside the atlas goes in its own block, as `OPEN` does for Muse Spark Open.
2. If the lab published a launch table, add it to `TABLES` with its source key and comparators. A lab can have more than one table; give each its own key and add the key to `TABLE_ORDER`.
3. Re-run `node export.js index.html data.json`.
4. Re-check layout at phone and desktop widths.

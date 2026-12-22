# Frontier Benchmark Atlas

Interactive pages comparing the frontier AI models released since September 2026 (the Gemini 4 models and Gemini Helium, Grok 4.7 in Cursor, the GPT-6 generation through GPT-6.3 Astra, the Claude 5.5 family, Opus 5.6 and Sonnet 5.6, Fable 5.1 and 5.2, and Meta's Muse models) on published benchmarks. Each page sets the labs' own claims beside rival tables and independent runs.

The repository also compares the agents that compile these pages. Every harness (Claude Code, Codex, Cursor, Antigravity, Grok Bot) starts from the paste-ready brief in [HARNESS.md](HARNESS.md) and publishes its own page, either under `harnesses/<id>/` here or in its own repository. The hub at `index.html` lists every compilation, loads each one's data live, and compares what each harness found and how it sourced it. Harnesses check for new releases every Monday.

Live site: https://minerclass.github.io/frontier-benchmark-atlas/

Related: the [AI Systems Atlas](https://minerclass.github.io/ai-systems-atlas/) introduces this comparison in its fourth station, "Read the scoreboard", after its stations on the labs, the chips and a prompt's path. [The Stack](https://minerclass.github.io/labs-on-silicon/) is the one-screen sketch of the same labs and chips.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Hub: harness cards, coverage of the newest models and cross-harness comparison |
| `harnesses/manifest.json` | Harness list the hub reads |
| `harnesses/<id>/` | One harness's page, `data.json` and `COMPILATION.md` |
| `harnesses/<id>/archive/<date>/` | Saved copies of a page and its data before a major update |
| `HARNESS.md` | Paste-ready brief for every harness: the request, sourcing rules, hub listing, Monday check-in |
| `PROMPT.md` | The request, verbatim |
| `SCHEMA.md` | The `data.json` format |
| `tools/validate.py` | Checks every `data.json` and lists disagreements between harnesses |

## View locally

The hub loads JSON, so open it through a local web server rather than as a file:

```bash
python -m http.server 8232
```

Then visit http://localhost:8232/.

## Status

| Harness | Where | Status |
| --- | --- | --- |
| Claude Code (Opus 5.6) | `harnesses/claude-code/` here | Compiled 13 Oct 2026; revision 7, 22 Dec 2026 |
| Cursor | [minerclass/frontier-model-matrix](https://github.com/minerclass/frontier-model-matrix) (root) | Linked; revision 5, 22 Dec 2026 |
| Grok Bot | [minerclass/frontier-model-matrix](https://github.com/minerclass/frontier-model-matrix/tree/master/grok-bot) (`grok-bot/`) | Archived; page updated 16 Nov 2026, data file 2 Nov 2026 |
| Codex (Surface ARM) | [minerclass/frontier-codex-observatory](https://github.com/minerclass/frontier-codex-observatory) | Archived; revision 7, 19 Nov 2026 |
| Antigravity (Surface ARM) | [minerclass/frontier-antigravity-observatory](https://github.com/minerclass/frontier-antigravity-observatory) | Archived; revision 4, 12 Nov 2026 |

The hub reads every linked compilation live. A harness whose last run is more than 30 days older than the newest one is shown under Archive and left out of the comparison unless a reader includes it. It returns when its `compiled` date in the manifest is updated.

Harnesses keep their own data formats and may live in their own repositories. The hub converts each format in the browser (`frontier-atlas/0.1`, Cursor's publisher files, Grok Bot's records). Nothing is copied between repositories.

Figures belong to their publishers. Numbers reflect what was published by the compile date and will change as evaluators rerun models.

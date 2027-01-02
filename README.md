# Gulf Cooperation Council (GCC): law history in git

<picture>
<source media="(prefers-color-scheme: dark)" srcset="data/effort-dark.svg">
<img alt="Gulf Cooperation Council law in this repository: what it holds, changes by the year they took effect, completeness against the official sources, and the correctness of what is held" src="data/effort-light.svg" width="880">
</picture>

Gulf Cooperation Council law as a git history: one file per article where an act runs in numbered articles and one file for the rest, one commit per act on the day it took effect, and the act itself as the commit’s author. `git blame` names the act behind every line; `git log` lists every change; picking a date gives the text in force that day.

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country’s law: this is the law of the Cooperation Council for the Arab States of the Gulf, which global-law reads at `international/gcc/acts/`.

**What is in it now:** law of the Cooperation Council for the Arab States of the Gulf: its Charter, agreements between the member states and with other countries, common laws on customs, trade, health, farming and the environment, the regulations made under them, model laws, and notices of its trade-remedies office.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| [`law/`](law/) | common laws and rules, by subject and year of adoption | 43 |
| [`regulation/`](regulation/) | regulations made under the common laws, by subject and year | 22 |
| [`model-law/`](model-law/) | model laws adopted as guidance for the member states, by subject and year | 16 |
| [`trade-notice/`](trade-notice/) | notices of the trade-remedies office, by year | 15 |
| [`agreement/`](agreement/) | agreements between the member states, by subject and year of signature | 12 |
| [`decision/`](decision/) | decisions of the Supreme Council and of the Secretary General | 2 |
| [`charter/`](charter/) | the Charter of 1981 | 1 |
| [`declaration/`](declaration/) | declarations of the Supreme Council | 1 |

Each act is a folder: `charter/art-004.md` is Article 4 of the Charter, on the Council’s objectives. [`STRUCTURE.md`](STRUCTURE.md) gives the full layout.

The text is in the language the publisher gives it in: Arabic (109), English (3). No translation is made.

## Questions as git commands

| Question | Command |
| --- | --- |
| Every change to Article 4 of the Charter | `git log -p --word-diff -- charter/art-004.md` |
| Which act wrote each line of Article 4 of the Charter? | `git blame charter/art-004.md` |
| The Charter, with the day it took effect and its author | `git log --format="%h %(trailers:key=In-force,valueonly,separator=) %an" -- charter` |
| Everything that took effect in 2003 | `git log --grep="^In-force: 2003" --format="%(trailers:key=In-force,valueonly,separator=) %s"` |
| Article 4 of the Charter as it stood on 1 January 1990 | `python tools/on.py 1990-01-01 charter/art-004.md` |

**Host it yourself easily.** All it takes is git and Python, and the tools run on your machine:

```sh
git clone --depth 1 https://github.com/lexifina/global-law && cd global-law
python3 tools/countries.py add international/gcc/acts
python3 tools/law.py show 2026-01-01 international/gcc/acts/charter/art-004.md
```

Opened in Claude Code, Cursor, VS Code or Codex, the clone also starts a local MCP server with the same tools ([MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md)).

## Dates

Each commit is dated by the day the act took effect, and carries it in its `In-force:` trailer; `In-force-basis:` says how that day was found, and the day of adoption is a trailer too where the source gives it.

- An act is dated by the day of entry into force its text or an official record gives, otherwise by its adoption.
- git cannot store a date before 1970: no commit here is that old.

Each commit is credited to the act that made it. Lexifina’s own commits are marked `Kind: documentation` or `Kind: correction`.

## How it is checked

- global-law’s `tools/check_corpus.py --strict` reads the history: every commit’s trailers parse, the dates are real days, and the folder layout is the standard one. Result: pass, 0 problems.
- Every commit that holds text names where it came from in `Source:` and how it was read in `Text-source:`; [`data/laws.csv`](data/laws.csv) lists them.
- Corrections to a text are commits of their own, so the earlier reading stays in the history: 11 so far.
- [`REPRODUCE.md`](REPRODUCE.md) says how the text was read and split, and how each day was chosen.
- global-law’s detectors of drafting mistakes ([vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities)) have not been run on it yet.

## What it does not show

- The Council has no single official collection of its acts. This record holds those whose text and day could be established; `data/pending.json` lists the others that are known, and why each is left out.
- Many acts are read from page images by text recognition and can contain reading errors. Where the published file stores its digits, numbers printed in Arabic-Indic digits were compared with them; in files that are only images, doubtful numbers were compared with the printed page.
- In the monetary union agreement, one line of article 13 and the heading of article 14 are missing from the gazette's page; they are taken from the edition of the Gulf Monetary Council.
- A common law binds inside a member state through a law of that state. The day given here is the Council's, not the day of any national law.
- Most common laws are read from the official gazettes of Bahrain and Oman, which print the Council's text after the national law that applies it. Only the Council's text is held.
- Model laws are guidance: the member states may follow them.
- The agreement on value added tax is given in the English edition of the Saudi tax authority. Its Arabic text is the authentic one.
- In Arabic texts, letters that the published file stores in the wrong order were put right against the printed page. In two notices the rows of the duty table are given as printed.
- 74 known acts are left out, each with the reason, in [`data/pending.json`](data/pending.json).
- 35 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit’s `Text-source:` says so.

## Sources

| Source | Used for |
| --- | --- |
| Secretariat General of the GCC, https://www.gcc-sg.org/ | the Charter, the Economic Agreement, the common law, the declaration and the notices |
| Legislation and Legal Opinion Commission of Bahrain, https://www.lloc.gov.bh/ | common laws, regulations and agreements printed in the official gazette |
| Decree and Qanoon, https://qanoon.om/ | the same, from the official gazette of Oman |
| Secretariat General editions held by the National Society for Human Rights of Saudi Arabia, https://nshr.org.sa/ | model laws and other printed editions |
| Publications Office of the European Union, https://publications.europa.eu/ | the day the 1988 agreement with the European Economic Community took effect |
| Zakat, Tax and Customs Authority of Saudi Arabia, https://zatca.gov.sa/ | the English edition of the agreement on value added tax |
| WIPO Lex, https://www.wipo.int/wipolex/en/treaties/details/417 | the day the Economic Agreement entered into force |
| Asharq Al-Awsat, https://en-archive.aawsat.com/2017/05/24/gcc-unified-vat-accord-comes-effect/ | the announcement that the agreement on value added tax was in force |

[`SOURCES.md`](SOURCES.md) also counts how the texts were read.

## Licence

See [`LICENSE`](LICENSE). The acts are official texts of the Gulf Cooperation Council, published without a statement on reuse. That file grants no rights in the acts themselves.
Neither the Council nor the publishers named in SOURCES.md endorse this repository. For anything that matters, read the official text.

Lexifina’s arrangement, commit messages, tables and tools are CC0 1.0.

## Visualisations

Charts drawn from this repository are not made yet; those across the world’s law are in [global-law](https://github.com/lexifina/global-law/tree/main/visualisations).

## More

From [lexifina/global-law](https://github.com/lexifina/global-law):

- [FEATURES.md](https://github.com/lexifina/global-law/blob/main/FEATURES.md): every feature, and what every corpus must support (`git blame`, `law.py`, the MCP tools)
- [FAQ.md](https://github.com/lexifina/global-law/blob/main/FAQ.md): questions and answers · [CONTRIBUTING.md](https://github.com/lexifina/global-law/blob/main/CONTRIBUTING.md): proposing changes · [MCP.md](https://github.com/lexifina/global-law/blob/main/MCP.md): the MCP server · [REPRODUCE.md](https://github.com/lexifina/global-law/blob/main/REPRODUCE.md): how it was built · [CHANGELOG.md](https://github.com/lexifina/global-law/blob/main/CHANGELOG.md)
- [FRESHNESS.md](https://github.com/lexifina/global-law/blob/main/FRESHNESS.md): how current each corpus is · [Monitoring](https://github.com/lexifina/global-law/tree/main/monitoring): whether updates are running · [WATCHING.md](https://github.com/lexifina/global-law/blob/main/WATCHING.md): how each official source is watched for changes
- [performance/](https://github.com/lexifina/global-law/tree/main/performance): how fast the tools are, measured
- [visualisations/](https://github.com/lexifina/global-law/tree/main/visualisations): charts and bridges across the world's law
- [Vulnerabilities](https://github.com/lexifina/global-law/tree/main/vulnerabilities): mistakes in legislation as published

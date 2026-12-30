# Gulf Cooperation Council (GCC)

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds law of the Cooperation Council for the Arab States of the Gulf: its Charter, agreements between the member states, the common law on dumping, subsidies and safeguards, and notices of its trade-remedies office.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `trade-notice/` | notices of the trade-remedies office, by year | 7 |
| `agreement/` | agreements between the member states, by subject and year of signature | 2 |
| `charter/` | the Charter of 1981 | 1 |
| `declaration/` | declarations of the Supreme Council | 1 |
| `law/` | common laws, by subject and year of adoption | 1 |
| `decision/` | decisions of the Secretary General | 1 |

Each act is one commit, credited to the act and dated by the day it took effect. To read an act on a day: `python tools/on.py 2009-11-07 trade-notice/2009/1`.

Language: Arabic (10), English (3).

## Limits of this record

- Only a small part of the law of the Gulf Cooperation Council is held. `data/pending.json` lists the acts left out and why.
- The agreement on value added tax is given in the English edition of the Saudi tax authority. Its Arabic text is the authentic one.
- The common law on trade remedies was revised later; the revision is not held.
- In Arabic texts, letters that the published file stores in the wrong order were put right against the printed page. In two notices the rows of the duty table are given as printed.
- 36 known acts are left out, each with the reason, in `data/pending.json`.

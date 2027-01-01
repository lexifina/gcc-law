# Gulf Cooperation Council (GCC)

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law. This repository holds law of the Cooperation Council for the Arab States of the Gulf: its Charter, agreements between the member states and with other countries, common laws on customs, trade, health, farming and the environment, the regulations made under them, model laws, and notices of its trade-remedies office.

| Folder | What it holds | Acts |
| --- | --- | ---: |
| `law/` | common laws and rules, by subject and year of adoption | 43 |
| `regulation/` | regulations made under the common laws, by subject and year | 22 |
| `model-law/` | model laws adopted as guidance for the member states, by subject and year | 16 |
| `trade-notice/` | notices of the trade-remedies office, by year | 15 |
| `agreement/` | agreements between the member states, by subject and year of signature | 12 |
| `decision/` | decisions of the Supreme Council and of the Secretary General | 2 |
| `charter/` | the Charter of 1981 | 1 |
| `declaration/` | declarations of the Supreme Council | 1 |

Each act is one commit, credited to the act and dated by the day it took effect. To read an act on a day: `python tools/on.py 2000-12-31 decision/supreme-council/2000/civil-service-equality`.

Language: Arabic (109), English (3).

## Limits of this record

- The Council has no single official collection of its acts. This record holds those whose text and day could be established; `data/pending.json` lists the others that are known, and why each is left out.
- Many acts are read from page images by text recognition and can contain reading errors. Where the published file stores its digits, numbers printed in Arabic-Indic digits were compared with them; in files that are only images, doubtful numbers were compared with the printed page.
- In the monetary union agreement, one line of article 13 and the heading of article 14 are missing from the gazette's page; they are taken from the edition of the Gulf Monetary Council.
- A common law binds inside a member state through a law of that state. The day given here is the Council's, not the day of any national law.
- Most common laws are read from the official gazettes of Bahrain and Oman, which print the Council's text after the national law that applies it. Only the Council's text is held.
- Model laws are guidance: the member states may follow them.
- The agreement on value added tax is given in the English edition of the Saudi tax authority. Its Arabic text is the authentic one.
- In Arabic texts, letters that the published file stores in the wrong order were put right against the printed page. In two notices the rows of the duty table are given as printed.
- 74 known acts are left out, each with the reason, in `data/pending.json`.
- 35 acts were read, whole or in part, from scans by text recognition and can hold reading errors. Each commit's `Text-source:` says so.

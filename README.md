# Hyeok Yun

I build AI tools for legal and economic documents, and test whether they get things right.

Data Scientist at CEDA (Center for Economics and Data Analytics), Bae, Kim & Lee — empirical analysis for competition-economics work · M.S., KAIST · Ex-founder of WGLG (LightQ)

### Research — LLM reliability

- **Ideological Bias in LLMs' Economic Causal Reasoning** — COLM 2026 · [arXiv](https://arxiv.org/abs/2604.21334)
- **In-Context Examples Suppress Scientific Knowledge Recall in LLMs** — COLM 2026 · [arXiv](https://arxiv.org/abs/2604.27540)
- **EconCausal: A Context-Aware Economic Reasoning Benchmark for Large Language Models** — NeurIPS 2026 EconML Workshop · [arXiv](https://arxiv.org/abs/2510.07231) · [code](https://github.com/econaikaist/econcausal-benchmark) · [dataset](https://huggingface.co/datasets/qwqw3535/econcausal-benchmark)
- **Tracking Economic Disparities in North Korea: Satellite Imagery Analysis Using AI with Policy Insights** — ACM GoodIT '25 · [DOI](https://doi.org/10.1145/3748699.3749786)

### Building

- **[KFTC Decision Search](https://github.com/hyeokyun-kr/kftc-decision-search)** — Indexes Korean competition decisions locally (20,342 PDFs in the 16 December 2026 snapshot), masks text the public PDFs left under black redaction boxes, and serves it to AI assistants over MCP. Case-name search on law.go.kr returned nothing for 9 of 11 test queries; this index finds them in the text.
- **[KFTC Cartel Fine Calculator](https://github.com/hyeokyun-kr/kftc-cartel-fine-calculator)** — One-page calculator for KFTC cartel fines under five versions of the fining notice, with practice from 125 recent decisions alongside. Recomputes 350 of 353 actual fines to the won; rule tables checked line by line against the notice. [Demo](https://hyeokyun-kr.github.io/kftc-cartel-fine-calculator/).
- **[KR Public Data Hub](https://github.com/hyeokyun-kr/kr-public-data-hub)** — Local app that puts Korean public economic data (KOSIS, ECOS, OpenDART, KFTC business groups, data.go.kr) behind one search, with previews and downloads that record where every number came from. About 124,000 values checked against the source APIs, 0 mismatches.
- **[Gongmun Writer](https://github.com/hyeokyun-kr/gongmun-writer)** — Offline browser app that reads a Korean regulator's letter (PDF, HWP, HWPX, Word) and drafts the law firm's reply in its Word template. Parses Hangul files in the browser with its own decoder; no server. [Demo](https://hyeokyun-kr.github.io/gongmun-writer/dist/gongmun-writer.html) with fictitious data.
- **[CaseFlow](https://github.com/hyeokyun-kr/caseflow)** — Fixed, offline status screen for a legal matter. ChatGPT reads the matter's Outlook e-mails and fills one JSON format; the screen shows overdue work, upcoming deadlines and open replies, for the team or one person. Version 0.1, in a pilot on one matter. [Demo](https://hyeokyun-kr.github.io/caseflow/) with a made-up matter.
- **[KFTC Press Release Drafter](https://github.com/hyeokyun-kr/kftc-press-drafter)** — Grades new KFTC press releases and drafts Korean and English client alerts in Word, with the points a lawyer must check highlighted. Facts come only from the press release; the example draft is shown with every fix made after a fact check.
- **[KR Competition News Alert](https://github.com/hyeokyun-kr/kr-competition-news-alert)** — E-mail alerts for Korean competition-law news. Every 10 minutes on weekdays an LLM checks each new article against the stories already sent and mails only new stories and follow-ups. In use for a law firm's competition group since November 2026: 100,342 articles judged and 2,117 stories sent in 198 e-mails through 14 December 2026.
- **[KR Competition News Desk](https://github.com/hyeokyun-kr/kr-competition-news-desk)** — A reading desk on top of the news alert. An LLM marks the stories someone should act on today; a PC dashboard pins them until confirmed and opens a forwarding e-mail, and an Android app (Firebase) pushes them one by one and the rest as one digest at the mail times. Piloted on one phone since 14 December 2026. [Demo](https://hyeokyun-kr.github.io/kr-competition-news-desk/) with made-up stories.
- **[KR Bid-Rigging Screens](https://github.com/hyeokyun-kr/kr-bid-rigging-screens)** — Bid-rigging screens from the economics literature on Korean public procurement data, checked against six KFTC school-uniform cartel decisions. Work in progress: across 2,969 tenders the screens point different ways by case (AUC 0.73–0.84 in Gumi and Yongin Cheoin, 0.39–0.40 in Gwangju; Gumi and Gwangju labels come from case rules, not tender-by-tender lists), so a pooled score alone does not show whether a screen works.
- **[Alpha Signal Ledger](https://github.com/hyeokyun-kr/alpha-signal-research)** — Forward test of a rule-based Korean stock strategy and two LLM reviewers (Claude Opus 5.5, GPT-6.1 Sol). Since 23 November 2026 the ledger has recorded daily signals, available reviews and missing responses. RFC 3161 timestamps anchor the scoring rules and the daily records before each return window begins. A 15-year historical test of the same rules found no reliable edge after costs. Forward results due May 2027.
- **[KR Audit Monitor](https://github.com/hyeokyun-kr/kr-audit-news-collector)** — Collects news and press releases on competition-law issues during the National Assembly's annual audit, one row per article, with collection rounds shared across computers. Used during the 2026 audit.
- **[29M](https://github.com/hyeokyun-kr/HY_29M)** — In-car app (Pleos Connect, Android) that warns at night when stopping distance at the current speed exceeds how far the low beams let you see a pedestrian (29 m). Entry to Hyundai Motor Group's in-vehicle app contest, 2026.
- **[LightQ](https://ed-yun.notion.site/LightQ-d8e5f7705c83420b89978e762ae4d39a)** — Remote-assistance app with real-time video drawing. Founded WGLG and took it from 100 customer interviews to launch on Android and iOS. Patent application KR 10-2022-0132253.

### Links

[Homepage](https://hyeokyun-kr.github.io) · [CV](https://hyeokyun-kr.github.io/CV_Hyeok%20Yun_Dec2026.pdf) · [LinkedIn](https://www.linkedin.com/in/hyeok-ed-yun-310ab1326/)

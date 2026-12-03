# External Skills — Shortlist, Tested 3 Dec 2026

Source: public GitHub skills libraries, mainly anthropics/skills and anthropics/claude-plugins-official. Do not copy a skill in blind — test it on a real Tribe Labs job first, keep what helps, drop what does not.

## Web design — tested

### frontend-design (anthropics/skills)
Source: https://github.com/anthropics/skills/tree/main/skills/frontend-design
What it does: distinctive, intentional visual design for new UI — aesthetic direction, typography, layout that does not read as templated defaults. Hero first, one or two typefaces, deliberate palette, motion used sparingly.
Test on Tribe Labs hub (3 Dec 2026): PASS, with a note. The hub already follows the dark navy concept, so the skill did not change the look. Its useful push was: stop using generic numbered markers and single-word accent headlines, and ground each page in its subject — trading, not generic SaaS. Keep for website builds, especially Simply Skin and local business sites.

### web-artifacts-builder (anthropics/skills)
Source: https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder
What it does: build web pages and apps as shareable artifacts, with design and testing guidance.
Test: not yet tested on a real build. Next test: use it for the next Tribe Labs website build.

### canvas-design (anthropics/skills)
What it does: design for canvas / visual pages.
Test: not yet tested.

### theme-factory, brand-guidelines (anthropics/skills)
What they do: consistent themes and brand rules across pages.
Test: not yet tested. Useful once Tribe Labs has a settled brand palette.

## Market analysis — vetted, not yet adopted

There is no official market-analysis skill in anthropics/skills. Community options found on GitHub, all need vetting before use:

- Phideround/realmarketapi-agent-skills — 161 skills for market data, technical analysis, risk, trading strategies, quant research. Needs a RealMarketAPI account, so not free-first.
- axjing/stockaskill — stock selection for A-share / HK / US markets and funds. Stock-focused, not XAUUSD, and not tested.
- ElmatadorZ/Money-Atlas-Intelligence-OS — financial markets / macro intelligence system. Untested, and its claims need checking against our own backtests.

Verdict: do not adopt any market-analysis skill yet. Our own trading rules, risk note and backtest summary in this repo are the trusted source for XAUUSD. Test a community market skill only on a known backtest, and only if it is free and does not invent data.

## Other useful official skills

- docx, xlsx, pptx, pdf — create and edit documents, spreadsheets, decks and PDFs. Useful for launch packs, education and client work.
- doc-coauthoring — write documents with a user, useful for education lessons.
- webapp-testing — test a web app before calling it done.

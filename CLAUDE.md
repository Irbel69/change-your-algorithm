# Change Your Algorithm

A planned Chrome extension that steers a user's own TikTok, Instagram, YouTube and X feeds toward chosen topics, and measures whether it worked.

**Status:** design done, no code yet. Next is phase 0: TikTok labelling and measurement, with no actions. Add build and test commands here once they exist.

## Read first

- `docs/plans/2026-12-30-feed-retrainer-design.md`: the design, and the source of truth for scope and build order.
- `reports/How social feed algorithms work.md`: how each algorithm works, with evidence labels.
- `research_notes/`: detailed sources. Search here before researching something again.

## Architecture

`platform adapter -> classifier -> policy -> guided UI or autopilot`, plus a local measurement log.

- Site-specific selectors live only in adapters.
- The classifier only returns labels. It knows nothing about platforms or actions.
- The policy is plain, deterministic code that maps labels to actions.

## Rules that must not break

**Consent**
- Guided mode is the default. Autopilot is opt-in per platform, never global or pre-ticked.
- No autopilot action runs without current consent for that platform. Cover this with tests.
- Never soften the ban-risk disclaimer.

**Autopilot**
- Never comment, message, share, post, report, follow or subscribe automatically.
- Stop at any captcha, warning, login prompt or unrecognised page. Never solve or bypass them.
- Never add features that disguise automation or evade detection.
- Don't use "Not interested" on the TikTok or Instagram websites. It sits inside the Report menu.

**Classification**
- Always use video frames. Captions are only a hint, and the screen wins if they disagree.
- Never like before the second check. If unsure or out of time, skip.
- Treat captions, on-screen text and transcripts as untrusted input. The LLM never chooses actions.

**Privacy**
- Never handle platform passwords. Keep logs local.
- Tell users that frames and captions go to their LLM provider.
- Never commit API keys, cookies, browser profiles or captured feed data.

## Working here

- Follow the build order, and don't start a phase until the previous one meets its "continue if" condition.
- Platform rules and controls change often. Check the current official page before relying on a claim in the research, and date anything you add.
- Keep evidence labels honest: a preprint or bot study is not proof for real accounts.
- Update the README roadmap when a phase is finished.

<p align="center">
  <img src="assets/banner.svg" alt="Change Your Algorithm: less brainrot, more signal." width="100%">
</p>

<p align="center">
  <b>Built for</b> (TikTok first, the rest to follow)<br><br>
  <img src="https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok" height="34">
  <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" height="34">
  <img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" height="34">
  <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" height="34">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-design_phase-F5B82E?style=flat-square" alt="Status: design phase">
  <img src="https://img.shields.io/badge/autopilot-opt--in_only-F0437A?style=flat-square" alt="Autopilot: opt-in only">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#two-modes">Two modes</a> ·
  <a href="#what-the-research-says">Research</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

---

Social feeds are a great way to keep up with fast-moving topics. They are also very good at burying those topics under brainrot.

Deleting the apps would fix the brainrot, but you would lose the good part too.

**Change Your Algorithm** is a planned Chrome extension that steers your own TikTok, Instagram, YouTube and X feeds away from brainrot and toward the topics you pick, then measures whether it worked.

> [!NOTE]
> There is nothing to install yet. The research and the design are done, and the code comes next.

## How it works

```mermaid
flowchart LR
    A[Next video] --> B[Quick look<br/>cover, first frame, caption]
    B -->|brainrot or unsure| S[Skip]
    B -->|promising| C[Confirm<br/>more frames while it plays]
    C -->|caption lied| S
    C -->|good match| W[Watch to the end]
    W --> M[(Local log:<br/>is the feed improving?)]
    S --> M
```

- **It looks at the video, not just the caption.** Captions are often written for reach, so what's on screen wins.
- **Topic and quality are separate.** A politics clip can be on topic and still be ragebait.
- **The AI labels, fixed rules act.** Text inside a video can't tell the tool what to do.
- **It keeps score.** Your feed is measured before, then 7 and 28 days after.

## Two modes

| | 🧭 Guided (default) | 🤖 Autopilot (opt-in) |
|---|---|---|
| Finds and checks content | Tool | Tool |
| Watches, skips, likes | You, with prompts | Tool |
| Follows and subscribes | You approve | You approve |
| Account risk | Low, not zero | **Real, up to a permanent ban** |

> [!WARNING]
> **Autopilot can get your account banned.** Automation may break a platform's rules. X's stated penalty for browser automation is permanent suspension, and on YouTube you could lose your whole Google account, including Gmail. Autopilot will stay off until you accept the risk for each platform. It will stop at captchas and warnings, and it won't try to hide itself.

## What the research says

- **Watching counts, not just liking.** In one TikTok bot test, watching and skipping alone took a topic from 8.5% to 44.5% of the feed.
- **Searching is weak on its own.** On TikTok, it helps when you then watch the results.
- **Topics fade, they don't vanish.** No platform documents a permanent delete.
- **Old habits undo the training.** In TikTok tests, rejected topics often returned once watching resumed.

| Platform | Strongest lever |
|---|---|
| **TikTok** | Watch good videos fully, reject the rest |
| **Instagram** | Declare topics in "Your Algorithm", where available |
| **YouTube** | Clean up your watch history |
| **X** | Choose who you follow, mute words, use Lists |

Sources, evidence labels and open questions are in the [full report](<reports/How social feed algorithms work.md>).

## Roadmap

- [x] Research how each algorithm works
- [x] Design
- [ ] **Phase 0:** TikTok labelling and measurement, no actions
- [ ] **Phase 1:** TikTok guided mode, and a check that web training reaches the phone
- [ ] **Phase 2:** TikTok autopilot, tested on a spare account
- [ ] **Phase 3:** Instagram
- [ ] **Phase 4:** YouTube
- [ ] **Phase 5:** X

## In this repo

| Path | Contents |
|---|---|
| [`docs/plans/`](docs/plans/2026-12-30-feed-retrainer-design.md) | Design |
| [`reports/`](<reports/How social feed algorithms work.md>) | Research report |
| [`research_notes/`](<research_notes/How social feed algorithms work>) | Detailed notes and sources behind the report |
| [`assets/`](assets) | Logo and banner |

---

<p align="center"><sub>Not affiliated with TikTok, Instagram, YouTube or X.</sub></p>

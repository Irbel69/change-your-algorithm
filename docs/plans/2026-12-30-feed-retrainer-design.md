# Feed retrainer design

Date: 2026-12-30. Status: draft for review.
Background: [research report](<../../reports/How social feed algorithms work.md>)

## 1. Goal

Shift a user's TikTok, Instagram, YouTube and X feeds toward topics they choose and away from junk, with as little effort as possible, and prove with measurements whether it worked.

Out of scope for version 1: Bluesky, Threads, Facebook, LinkedIn, Reddit, a phone app.

## 2. Two modes

| | Guided (default) | Autopilot (opt-in) |
|---|---|---|
| Finds, classifies and ranks content | Tool | Tool |
| Watches, skips, likes | User, following prompts | Tool |
| Follows / subscribes | User approves | User approves |
| Account risk | Low, not zero | Real: restriction or permanent ban |

Both modes share the same classifier and rules. Only the last step differs: show the suggested action, or perform it.

### Opting in to autopilot

- Off by default and enabled **per platform**, never globally.
- Shown before enabling, with an unticked checkbox and a "Stay in guided mode" button of equal prominence.
- Asked again if the platform's terms or our autopilot actions change.
- One-click stop, always visible while running.

Draft text (platform line changes):

> **Autopilot can get your account banned.**
> It watches, skips and likes for you. This may break [platform]'s rules.
> - TikTok: your account may be restricted or banned.
> - Instagram: your account may be restricted or disabled.
> - X: the stated penalty for browser automation is permanent suspension.
> - YouTube: you could lose your whole Google account, including Gmail, Drive and Photos.
>
> We can't prevent this or recover your account. Don't use autopilot on an account you can't afford to lose.
> [ ] I understand and want to turn on autopilot for [platform].

### Autopilot limits

- No comments, messages, shares, posts or reports.
- No automatic follows or subscriptions.
- Fixed session limit and daily limit.
- Stops at any captcha, warning, login prompt or unrecognised page, and tells the user. It never tries to solve or bypass them.
- No features for disguising automation.

## 3. Strategy per platform

| Platform | One-time setup (user) | Guided session | Autopilot adds |
|---|---|---|---|
| TikTok | Keyword filters and Manage topics, in the app | Search a topic, watch about 25 good results, then watch or skip in For You | Search, watch, skip, like |
| Instagram | "Your Algorithm" if available, political content to "Ver más", hidden words, in the app | Watch, skip and like in Reels | Watch, skip, like |
| YouTube | Delete junk history, block junk channels | Approve a playlist and channels, then watch the playlist | Watch, like, "Not interested" |
| X | Muted words, one List per topic | Open ranked picks, like or follow | Like, "Not interested" |

On the TikTok and Instagram websites, the documented or observed "not interested" option sits inside the Report menu. Autopilot will not use it, to avoid filing false reports. Guided mode tells the user to do it in the app.

## 4. Architecture

A Chrome extension. It runs in the user's own logged-in session, so we never handle passwords, and the same code serves both modes.

```
Platform adapter -> Classifier -> Policy -> Guided UI  (suggest)
      |                                  -> Autopilot  (perform)
      +-> Measurement log (local)
```

- **Platform adapter:** one per site. Reads the current item, and exposes `next`, `like`, `search` and so on. All site-specific selectors live here.
- **Classifier:** turns an item into a label. Knows nothing about platforms or actions.
- **Policy:** fixed rules turning a label into an action. The LLM never chooses actions, so text inside a video or caption cannot control the account.
- **Measurement log:** local storage of labels, actions and topic share.

Alternative considered: a Playwright desktop script. It is easier for scheduled runs and local speech-to-text, but harder for non-developers to install and needs a separate logged-in profile.

Limits: Chrome must be open and the tab visible for autopilot. The Chrome Web Store may reject an extension with autopilot; check its policies before phase 2, with GitHub-only distribution as the fallback.

## 5. Classification

The caption is a hint. What is on screen wins if they disagree.

| Check | When | Input | Outcome |
|---|---|---|---|
| 1. Quick look | Before or within about 2 s | Cover, first frame, caption, hashtags, author | Junk or unsure: skip. Promising: continue |
| 2. Confirmation | At about 3, 6 and 10 s | Three more frames, including on-screen text | Match: finish, maybe like. Mismatch: leave |

```json
{
  "topic": "spanish_politics",
  "quality": "good | ragebait | clickbait | low_value",
  "caption_matches_content": true,
  "confidence": 0.91
}
```

- No answer in time means skip.
- Likes happen only after check 2.
- Accounts whose captions repeatedly mislead are skipped at check 1.
- The provider is swappable and users bring their own API key. Estimated cost: at most about $0.45 per 1,000 videos.
- Frames and captions are sent to the LLM provider. The user must be told this during setup.
- Later: local speech-to-text for talking-head videos without subtitles.

## 6. Measurement

- **Before:** label at least 100 feed items per platform, without acting on them. This viewing itself sends a small signal.
- **After:** repeat on days 7 and 28.
- **Metrics:** share on chosen topics, share of junk, and time spent. A better feed that takes more of the user's time is not a clear win.

## 7. Error handling

| Problem | Behaviour |
|---|---|
| Site layout changed | Stop that platform, show "needs update" |
| LLM error or timeout | Skip the item; stop after 5 in a row |
| Captcha, warning, logged out | Stop, notify, keep autopilot off until the user re-enables it |
| Session or daily limit reached | Stop and show summary |

## 8. Testing

- Policy: unit tests for every label and action combination.
- Classifier: about 100 items also labelled by hand, including misleading captions.
- Adapters: saved page fixtures, plus a manual smoke test on a spare account.
- Consent: tests that no autopilot action can run without current consent for that platform.

## 9. Build order

| Phase | Deliverable | Continue if |
|---|---|---|
| 0 | TikTok labeller and measurement, no actions | At least 90% of items it calls "good" really are (proposed bar) |
| 1 | TikTok guided mode | Topic share rises on the web feed |
| 2 | TikTok autopilot on a spare account | It works, and we know what restrictions appear |
| 3 | Instagram | Phone check passed (below) |
| 4 | YouTube | API compliance audit requested before public release |
| 5 | X | Decision on publisher risk (below) |

**Phone check, during phase 1:** use only the website for a week, then label the phone feed. If web sessions don't change it, reconsider the extension before phase 3.

## 10. Open risks

- **The disclaimer covers users, not the publisher.** X's terms prohibit distributing products that enable violations, and Meta has permanently disabled a tool developer's accounts. Publishing autopilot could cost the maintainer their own accounts. Get legal advice before public release.
- Guided mode may still count as automated collection, because it sends page content to an LLM.
- Junk viewing outside the tool can undo the training.
- Autopilot performance on established accounts is unproven.

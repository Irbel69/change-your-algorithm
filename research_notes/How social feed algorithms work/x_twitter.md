# X (Twitter) For You feed: what a viewer's behaviour changes (as of 30 Dec 2026)

Evidence labels: **OFFICIAL CODE** / **OFFICIAL STATEMENT** / **PEER-REVIEWED OR AUDIT** / **PRESS** / **FOLKLORE**.

Method: `xai-org/x-algorithm` was cloned and read (never executed) at HEAD `303c941`, 24 Dec 2026. `twitter/the-algorithm` was read at HEAD `c54bec0`, 3 Sep 2025, and `the-algorithm-ml` at HEAD. Weight history was rebuilt by comparing `param.rs` across commits. Press and docs were read through a summarising fetch tool, so press quotes are less certain than code quotes. "Search summary only" marks items where the page itself was not opened.

Three cautions that apply throughout:
- Blog posts citing "reply = 13.5x, profile click = 12x" repeat April 2023 weights. Those are **obsolete**.
- Even "August 2026" weights are already out of date; the repo has changed several times since.
- Code shows what the system can use and its published defaults. It does not show measured effects on a feed. X says it runs experiments and that defaults are synced to "primary production values" ([README, Experiments and Configuration](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#experiments-and-configuration)).

## 1. How does the current (2026) system work, and what has changed during 2026?

### Takeaway
A transformer ("Phoenix") reads your recent action history, predicts how likely you are to take each action on each candidate post, and a published weighted sum turns that into a score. Since 13 Aug 2026 the weights are public, and the repo has been updated on most weekdays.

### Cited Findings
**Release timeline (OFFICIAL CODE)**
- 20 Jan 2026, commit `aaa167b`: first release. Weights were withheld: `home-mixer/lib.rs` marks `params` as "Excluded from open source release for security reasons" — [lib.rs at aaa167b](https://github.com/xai-org/x-algorithm/blob/aaa167b/home-mixer/lib.rs)
- 15 May 2026, commit `e414c17`: added a small pre-trained model, the Grox content classifiers, followed-topic hydration and topic sources. First code reference to "snoozed topics" — [README at e414c17](https://github.com/xai-org/x-algorithm/blob/e414c17/README.md)
- 13 Aug 2026, commit `47c1bcd`: published the weights, visibility filtering, SimClusters and training code — [README, August 13th](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#august-13th-2026)
- 8 Oct 2026: "Ranking predicts time spent much better" — [README](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#october-8th-2026)
- 13 Oct 2026, commit `e1a0375`: retrieval is "now also trained to surface posts that people read all the way through" — [README](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#october-13th-2026)
- Still withheld: Grox LLM prompts and some botmaker rules — [README, What's not in this repo](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#whats-not-in-this-repo)

**Pipeline (OFFICIAL CODE, Dec 2026)**
- In-network posts come from Thunder. Out-of-network posts come from Phoenix retrieval, SimClusters and a shared popular-posts list. One model ranks them all — [README, Overview](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#overview)
- Posts older than 48 hours, already-seen posts, and out-of-network replies and reposts are removed before scoring — [README, Filtering](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#filtering)
- Out-of-network posts are multiplied by 0.75 (`OonWeightFactor`), or 0.5 in topic feeds. The same factor applies to replies and reposts from followed accounts — [vm-ranker/params.rs](https://github.com/xai-org/x-algorithm/blob/303c941/vm-ranker/params.rs), [scoring.rs](https://github.com/xai-org/x-algorithm/blob/303c941/xai-value-model/scoring.rs)
- Author diversity: decay 0.5, floor 0.25. By the published formula, an author's 1st, 2nd and 3rd posts get about 1.0, 0.625 and 0.44 — [vm-ranker/params.rs](https://github.com/xai-org/x-algorithm/blob/303c941/vm-ranker/params.rs), `diversity_multiplier` in [scoring.rs](https://github.com/xai-org/x-algorithm/blob/303c941/xai-value-model/scoring.rs)
- A final diversity rerank (DPP) over post embeddings is on by default. `TopicDppEnabled` is false — [vm-ranker/params.rs](https://github.com/xai-org/x-algorithm/blob/303c941/vm-ranker/params.rs)
- "User debiasing" is on for like, reply, repost, quote, click and share predictions. It recentres your predicted probability using your own typical rate versus the global one — [vm-ranker/params.rs](https://github.com/xai-org/x-algorithm/blob/303c941/vm-ranker/params.rs), [debias.rs](https://github.com/xai-org/x-algorithm/blob/303c941/vm-ranker/scoring/debias.rs)

### Inferences
- With debiasing on, liking everything indiscriminately should carry less information than liking selectively. This follows from the design; X does not state it.

### Gaps
- No fixed in-network/out-of-network split is published for 2026.
- The production model weights are not released, so no one outside X can compute how one action changes a real account's scores.

## 2. What are the current weights, and what do they mean for a viewer?

### Takeaway
Weights multiply the model's *prediction of your behaviour*, not raw counts. Negative predictions carry very large weights because those actions are rare. The practical goal is to teach the model that you would like, read or click topic A, and would reject topic B.

### Cited Findings
**Published defaults at 24 Dec 2026 (OFFICIAL CODE)** — [home-mixer/params/param.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/params/param.rs), [vm-ranker/params.rs](https://github.com/xai-org/x-algorithm/blob/303c941/vm-ranker/params.rs)

| Predicted action | Weight | Value on 13 Aug 2026 |
|---|---|---|
| Post a video (after viewing) | 25.0 | absent (0.0 when added 30 Oct; 25.0 from 15 Dec) |
| Share via copy link | 20.0 | 20.0 (set to 0 on 13 Nov, restored 18 Nov) |
| Quote | 7.0 | 5.0 |
| Reply | 5.0 (+15 if you mutually follow the author) | same |
| Share via DM | 5.0 | 5.0 |
| Follow author | 4.0 | 4.0 |
| Share | 2.118 | 2.0 |
| Repost | 1.0 | 1.0 |
| Like | 0.708 | 0.5 |
| Dwell time inside an opened post | 0.385 per unit | 0.0 (0.4 from 29 Sep) |
| Click (open the post) | 0.274 | 0.4 |
| Open link | 0.2 | 0.2 |
| Dwell (yes/no) | 0.05 | 0.0 |
| Photo expand; quoted-post click | 0.05 each | same |
| Dwell time in feed | 0.0075 per unit | 0.004 |
| Time on profile after a profile click | 0.01 | not checked |
| Video continuation seconds | 0.005 | not checked |
| Profile click; video quality view; Grok analyze | 0.0 | 0.0; 0.05; absent |
| Not dwelled (scrolled past) | -0.02 | -0.02 |
| Block author | -31.2 | -31.2 |
| Mute author | -58.8 | -58.8 |
| **Not interested** | **-61.8** | **-43.2** |
| Report | -234.0 | -234.0 |

- The "not interested" weight was raised in six recorded steps: -43.2 (13 Aug), -47.52 (29 Sep), -52.27 (14 Oct), -53.07 (5 Nov), -55.72 (2 Dec), -61.8 (15 Dec) — [commit history of param.rs](https://github.com/xai-org/x-algorithm/commits/main/home-mixer/params/param.rs)
- X's own warning (OFFICIAL STATEMENT, 14 Aug 2026): it is wrong to say "1 report cancels out 468 likes"; the weights are "a multiple on your own predicted probability", which is "substantially driven by your own behavior" — [README, August 14th](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#august-14th-2026)
- A code comment says the baseline probability of a report is "more than 1000x lower than a Like", which is why its weight is so large — [scoring.rs](https://github.com/xai-org/x-algorithm/blob/303c941/xai-value-model/scoring.rs)
- Bookmark has no term in the final score, although it exists as an action in your history (section 3) — `weighted_terms` in [scoring.rs](https://github.com/xai-org/x-algorithm/blob/303c941/xai-value-model/scoring.rs)

### Inferences
- A weight of 0 for profile clicks means the feed is not optimised to *cause* them. It does not mean your profile clicks are ignored; they remain part of the history input.
- The weights do not rank which of your own actions teaches the model most. That depends on unpublished learned parameters.

### Gaps
- The unit of the dwell-time predictions as they reach the scorer was not verified, so dwell and like contributions should not be compared numerically.

## 3. Which viewer actions are signals? Do passive views, profile clicks and searches count?

### Takeaway
Explicit and passive signals both count. Dwell, opening posts and scrolling past are in the action vocabulary, the training targets and the score. Profile clicks count as history. Search-query input exists in code but is switched off by default.

### Cited Findings
**Your history as model input (OFFICIAL CODE)**
- The ranker requests up to 2,048 history items (raised from 1,024 on 15 Dec 2026). Retrieval requests up to 1,024 — `MaxSeqLengthScoring`, `MaxSeqLengthRetrieval` in [param.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/params/param.rs). The public model config table still lists about 1,022 — [phoenix/README.md](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/README.md)
- Each history position carries the post, author, your actions, semantic content codes, product surface, time context and dwell time — [phoenix/README.md](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/README.md)
- Semantic IDs are codes derived from the post's text and media, giving "content-aware generalization" — [phoenix/README.md](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/README.md)
- The action vocabulary includes: like/unlike, reply, quote, repost, bookmark/unbookmark, share, copy link, DM share, click, profile click, hashtag click, link open, photo expand, video open and views, show-more expand, screenshot, translate click, follow/unfollow, block, mute, mute conversation, report, not interested (and undo), see fewer, not relevant, `RECAP_DWELLED` and `RECAP_NOT_DWELLED` — [bdsm/runtime/action_names.json](https://github.com/xai-org/x-algorithm/blob/303c941/bdsm/runtime/action_names.json) (same enum in [recsys.proto](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/crates/serving/xai-recsys-proto/proto/recsys.proto))

**Passive reading and scrolling**
- Dwell counts: it is a history input, a training target and a scored term (section 2).
- Scrolling past counts, weakly: "not dwelled" has weight -0.02 in ranking and is a *soft negative* in retrieval training — [recsys_two_tower_model.py](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/xrex/models/recsys_two_tower_model.py)
- Long dwell is a *positive* label for a dedicated retrieval head with weight 0.75 (`w_ld`), since 13 Oct 2026 — [xrecsys_two_tower.py](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/xrex/configs/xrecsys_two_tower.py)
- One training filter uses a 10-second dwell threshold. It keeps a long-dwell label only if there was a video view, or at least 10 s of dwell plus another qualifying action — `_LD_DWELL_THRESHOLD_SECS` in [recsys_batch.py](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/xrex/data/recsys/recsys_batch.py)

**What finds new out-of-network posts**
- In the combined retrieval config, the home head's positive label is the **like** only. Long dwell trains a separate head. The immersive video head uses like, reply, quote, repost, video view, follow, bookmark and share — [xrecsys_two_tower.py](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/xrex/configs/xrecsys_two_tower.py)
- Hard negatives in retrieval: report, not interested, see fewer, unfollow, block, mute, not relevant — [recsys_two_tower_model.py](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/xrex/models/recsys_two_tower_model.py)

**Profile clicks**
- Counted as a positive engagement in the viewer-history helper, alongside clicks, link opens and bookmarks — `POSITIVE_ENGAGEMENTS` in [viewer_history.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/util/viewer_history.rs)

**Searches**
- A component fetches up to 32 of your searches from the last 10 days as embeddings, dropping the text. It is **off by default** (`EnableRecentSearchQueriesHydration = false`, added 23 Oct 2026) but runs on shadow traffic — [recent_search_queries_query_hydrator.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/query_hydrators/recent_search_queries_query_hydrator.rs)
- No code in the published Python model (`phoenix/xrex`) reads that field (repository text search, 30 Dec 2026).

**Does an action outside the Home timeline count? (important, partly contradictory)**
- X's code comment says: for an account to count, the action "must take place on a post served in Home Timeline. Directly navigating to a post ... has no ranking impact" — [scoring.rs](https://github.com/xai-org/x-algorithm/blob/303c941/xai-value-model/scoring.rs)
- The history format nonetheless has surface codes for search results, profile pages, post details, explore and notifications — `ProductSurface` in [recsys.proto](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/crates/serving/xai-recsys-proto/proto/recsys.proto)
- The service that decides which surfaces enter the history is not in the repo; only its client call is — [scoring_sequence_query_hydrator.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/query_hydrators/scoring_sequence_query_hydrator.rs)

**Other personal inputs**
- Follow list, country, language, location, gender, age bracket and installed apps can be used as features — [phoenix/README.md](https://github.com/xai-org/x-algorithm/blob/303c941/phoenix/README.md)
- Followed topics are fetched and sent to the model (`EnableContextFeatures = true`) — [followed_grok_topics_query_hydrator.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/query_hydrators/followed_grok_topics_query_hydrator.rs). No published Python model code reads them, so their effect is unverified.

### Inferences
- Safest way to teach a topic: act on posts *as they appear in For You*, rather than from search or a profile. X's comment concerns ranking impact in an anti-brigading context, so whether search-surface likes personalise your own feed is unresolved.
- Lingering on outrage or bait, even without liking it, is a positive signal. Scrolling past quickly is only a weak negative.
- Opening a post and reading the replies has grown in importance since 29 Sep 2026, when that weight went from 0 to 0.4.

### Gaps
- No published value for how much one like, dwell or "not interested" shifts later recommendations.
- The home "dwelled" label's exact threshold outside the 10 s training filter was not found.

## 4. How do negative signals and topic removal work?

### Takeaway
There are two kinds. *Hard filters* (block, mute account, muted keywords, snoozed topics) remove posts with certainty. *Soft signals* ("not interested") lower predicted scores and generalise to similar posts, but guarantee nothing. No permanent "remove this topic" switch was found.

### Cited Findings
**Hard filters (OFFICIAL CODE)**
- Muted keywords: any candidate whose post text matches is removed before scoring. The match is token-based, not semantic: "widget" also catches "#widget"; "#launch" does not catch "launch"; a phrase must match as a phrase — [viewer_muted_keyword_filter.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/filters/viewer_muted_keyword_filter.rs)
- That filter reads only `tweet_text`; it does not read image or video content (same file).
- Blocks and mutes: all posts by blocked or muted accounts are removed. Quotes or reposts of accounts you *block* are also removed in this filter — [author_socialgraph_filter.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/filters/author_socialgraph_filter.rs)
- Excluded ("snoozed") topics: posts tagged with an excluded topic are dropped. Posts with **no topic label are dropped too**, which the unit test confirms — `test_excluded_topics_removes_matching_posts` in [topic_ids_filter.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/filters/topic_ids_filter.rs)
- The topic list includes AI, technology, software development, robotics, science, politics, elections, news, stocks & economy, business & finance, crime, celebrity, memes, sports (many leagues), gaming, crypto, dating and relationships. There is no Spain-specific or "Spanish politics" topic — [topic_ids_filter.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/filters/topic_ids_filter.rs)

**Soft signals (OFFICIAL CODE)**
- The post menu's main action is "not interested" (`DONT_LIKE`). Follow-ups are "show fewer posts from @user", "show fewer reposts from @user", "not relevant", and optionally "not interested in {topic}" — [feedback.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/util/urt/feedback.rs)
- That feedback metadata carries a 30-day lifetime (`FEEDBACK_TTL_MS`) — [feedback.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/util/urt/feedback.rs). No code in the 2026 repo was found that applies it as an author or topic filter.
- The "not interested in {topic}" option is off by default (`EnableTopicFeedbackContext = false`) — [param.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/params/param.rs)

**2023 behaviour, likely obsolete (OFFICIAL CODE)**
- "See fewer" filtered the author for a default 14 days — [HomeGlobalParams.scala](https://github.com/twitter/the-algorithm/blob/c54bec0/home-mixer/server/src/main/scala/com/twitter/home_mixer/param/HomeGlobalParams.scala). It then applied a score multiplier starting at 0.2 and recovering over 140 days — [FeedbackFatigueScorer.scala](https://github.com/twitter/the-algorithm/blob/c54bec0/home-mixer/server/src/main/scala/com/twitter/home_mixer/functional_component/scorer/FeedbackFatigueScorer.scala)
- No equivalent rule was found in the 2026 repo.

**Evidence that "not interested" works, from other platforms only**
- YouTube: the button removed 88% of unwanted recommendations on average, and 44% of participants did not know it existed (PEER-REVIEWED OR AUDIT, 2023; search summary only) — [arXiv 2307.14551](https://arxiv.org/html/2307.14551v3)
- TikTok: "not interested" reduced unwanted topics more reliably than skipping, but the topic often came back once users stopped signalling (AUDIT preprint, 2026; search summary only) — [arXiv 2605.10690](https://arxiv.org/html/2605.10690v1)

### Inferences
- Best recipe to make a topic disappear: a broad muted-keyword list for certainty, plus muting repeat-offender accounts, plus consistent "not interested" so the model generalises, plus not dwelling on the topic.
- Snooze is broad: because unlabelled posts are also dropped, it can remove niche posts you want.
- Global versus Spanish politics cannot be separated using X's own topics. Lists, follows and Spanish-language keywords are needed.

### Gaps
- No audit measuring "not interested", mute or snooze effectiveness on X was found.

## 5. Which user controls exist now, and which are on the web?

### Takeaway
Shipped: For You, Following with Popular/Recent sort, Lists, muted words, "not interested", and (Premium) Custom Timelines and 24-hour Snooze Topics. The promised "just ask Grok to change your feed" control was only shown as a prototype in June 2026, and no launch was found.

### Cited Findings
**Following tab**
- 27 Nov 2025: Musk said Following is now ranked by Grok and that you can still access "unfiltered chronological" — PRESS, [PiunikaWeb, 15 Feb 2026](https://piunikaweb.com/2026/02/15/x-following-feed-not-in-chronological-order-heres-what-we-know/)
- On web, an arrow next to "Following" switches Popular/Recent, including for non-Premium accounts. In the apps, the option appeared only for Premium as of 16 Feb 2026 — PRESS, [PiunikaWeb](https://piunikaweb.com/2026/02/15/x-following-feed-not-in-chronological-order-heres-what-we-know/)
- Following defaults to the most popular posts, with a desktop toggle to recent — PRESS, 31 Mar 2026 (search summary only; page returned 403), [Axios](https://www.axios.com/2026/03/31/twitter-feed-algorithim-lists-for-you-following)
- The code has both pipelines: a ranked Following feed that is in-network only, and a reverse-chronological one. The chronological one still applies muted keywords, blocks and mutes — OFFICIAL CODE, [server.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/server.rs), [reverse_chron_posts_pipeline.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/candidate_pipeline/reverse_chron_posts_pipeline.rs)

**Custom Timelines (launched 21 Apr 2026)**
- 75+ topics, labelled by Grok reading each post rather than by keywords. Up to 10 topics or lists can be pinned. Topics include Artificial Intelligence, software development, robotics, Politics, News, Elections, Stocks & Economy, and Business & Finance. The second post is an ad — PRESS, [TechCrunch, 22 Apr 2026](https://techcrunch.com/2026/04/22/hands-on-with-xs-new-ai-powered-custom-feeds/)
- Premium only at launch. Sources conflict on platform: iOS only per [TechCrunch](https://techcrunch.com/2026/04/22/hands-on-with-xs-new-ai-powered-custom-feeds/) and [Engadget](https://www.engadget.com/social-media/x-finally-adds-custom-timelines-103130966.html); iOS and web per other coverage (search summary only)
- They work better for topics you already engage with, according to X's head of product — PRESS, [TechCrunch](https://techcrunch.com/2026/04/22/hands-on-with-xs-new-ai-powered-custom-feeds/)

**Snooze Topics (announced 22 Apr 2026)**
- Hides chosen topics from For You for 24 hours; Premium, on iOS and web — PRESS, [Engadget](https://www.engadget.com/social-media/x-finally-adds-custom-timelines-103130966.html), [TechCrunch](https://techcrunch.com/2026/04/22/hands-on-with-xs-new-ai-powered-custom-feeds/)

**Topic focus filter for For You (test)**
- A filter that emphasises chosen topics in the main feed was in testing, initially for iOS in the US and Canada, then some Middle East countries — PRESS, [Social Media Today, 1 Mar 2026](https://www.socialmediatoday.com/news/x-tests-experimental-topic-feed-filter/813447/)

**Grok-steered feed**
- Musk promised in Sept 2025 that by November or December users could adjust the feed "just by asking Grok" — PRESS (search summary only), [Medianama](https://www.medianama.com/2025/09/223-x-elon-musk-ai-driven-feed-user-prompts/)
- 25 June 2026: Nikita Bier showed a prototype in which a Grok prompt produces topic-percentage sliders, saying "We've prototyped a million versions of sliders, prompts, etc." and "It's unclear that algo preferences can be expressed through toggles" — PRESS, [Roboin, 27 June 2026](https://roboin.io/article/en/2026/06/27/x-to-overhaul-recommendation-algorithm/)
- One low-quality outlet claimed in Jan 2026 that natural-language commands had already launched. This is uncorroborated: treat as FOLKLORE — [Seczine](https://seczine.com/technology/2026/01/xai-launches-userdriven-for-you-feed-powered-by-gr/)

**DSA non-profiled option**
- The code honours an account-level flag, `allow_for_you_recommendations`. When false, For You requests become in-network only — OFFICIAL CODE, [server.rs line 101](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/server.rs#L101)
- 26 Jan 2026: the European Commission extended its investigation into X's recommender-system obligations — OFFICIAL STATEMENT, [European Commission](https://digital-strategy.ec.europa.eu/en/news/commission-investigates-grok-and-xs-recommender-systems-under-digital-services-act)
- 16 July 2026: the action plan the Commission accepted covers the ad repository and researcher data, not recommenders — OFFICIAL STATEMENT, [European Commission](https://digital-strategy.ec.europa.eu/en/news/commission-accepts-xs-action-plan-comply-digital-services-act)

### Inferences
- Following set to "Recent", or a pinned List, is the practical non-profiled feed. Curated Lists per topic (ML, agents, economy, Spanish politics) avoid the ranker's engagement objective.
- The `allow_for_you_recommendations` flag may correspond to a user setting, but the resulting feed would still be ranked by your history, so it is not a non-profiled feed.

### Gaps
- Where, or whether, users can switch `allow_for_you_recommendations` in settings was not found.
- X help pages returned 403, so current menu wording is unverified. Nothing found confirms the status of Snooze or Custom Timelines after spring 2026, including Android and free accounts.
- Whether the older interests settings page still affects ranking is unverified.

## 6. How quickly does the feed adapt?

### Takeaway
The design is near-real-time: your history is fetched for each feed request, so a new action can affect a later one. X publishes no adaptation time, and no audit measuring it on X was found.

### Cited Findings
- The scoring history is requested from an aggregation service while building the feed — OFFICIAL CODE, [scoring_sequence_query_hydrator.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/query_hydrators/scoring_sequence_query_hydrator.rs)
- Scored posts are cached for 180 seconds and can be reused — OFFICIAL CODE, [redis_post_candidate_cache_side_effect.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/side_effects/redis_post_candidate_cache_side_effect.rs)
- A switch to rescore cached posts right after a "not interested" was added on 24 Dec 2026 but defaults to **false**. Skipping the cache on pull-to-refresh is also false — OFFICIAL CODE, [param.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/params/param.rs), [dont_like_rescore_query_hydrator.rs](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/query_hydrators/dont_like_rescore_query_hydrator.rs)
- Older evidence that a small number of actions shifts X only modestly: a 25 May to 2 June 2024 audit found follows had the clearest effect. The change in topic prevalence averaged 2.60 for follow (significant). Like averaged 2.72 but was significant for only one topic of three. Opening posts (0.60) and searching (-0.83) had no significant effect — PEER-REVIEWED OR AUDIT, [arXiv 2407.07227, Table 5](https://arxiv.org/html/2407.07227v1). **Predates the 2026 system.**

### Inferences
- Expect "not interested" to take effect after a few minutes or in the next session, not on the next scroll.
- Because up to 2,048 past items stay in the history, an established account probably needs sustained retraining. How long older items dominate is unknown.
- Hard filters (mutes, muted words) should apply at the next feed build.

### Gaps
- No days-to-adapt figure from X or from an audit. Creator-blog figures are FOLKLORE.

## 7. What do independent audits show?

### Takeaway
Several audits find that engagement ranking favours divisive or partisan content users do not say they want. Reranking X in the browser is proven feasible and changes attitudes slightly. All of these studies predate the 2026 Phoenix release.

### Cited Findings
- **Milli et al., PNAS Nexus, Mar 2025** (Twitter's earlier ranker): versus chronological, engagement ranking amplified emotionally charged, out-group hostile content, and users did not prefer the political tweets it chose. Ranking by stated preference reduced angry and hostile content but may reinforce agreeable content — PEER-REVIEWED, [arXiv 2305.16941](https://arxiv.org/abs/2305.16941)
- **Gauthier et al., Nature, 2026** (4,965 US users, 7 weeks, summer 2023): switching the algorithm on shifted opinions toward conservative priorities by about 0.08–0.12 SD. Switching it off did not reverse this, plausibly because users kept following accounts the algorithm had surfaced. The algorithmic feed showed more activists and much less traditional news — PEER-REVIEWED, via [PsyPost summary](https://www.psypost.org/2026/03/xs-feed-algorithm-shifts-users-political-opinions-to-the-right-new-study-finds-63556)
- **Piccardi et al., Science, 27 Nov 2025** (1,256 participants, 10 days, 2024 US campaign): a browser extension reranked X in real time with an LLM. Changing exposure to antidemocratic and partisan-animosity posts moved feelings toward the other party by about 2 points on a 100-point scale — PEER-REVIEWED, [arXiv 2411.14652](https://arxiv.org/abs/2411.14652v2)
- **Prama et al., Dec 2026 preprint** (Germany and Poland, 2025 elections): most recorded appearances of politicians' posts in the audited feeds came from right-wing parties, and parties at both extremes were amplified after controls — AUDIT, [arXiv 2612.06041](https://arxiv.org/abs/2612.06041)
- **Contrary evidence, late 2023** (243 users, 800,000+ tweets): the algorithmic timeline showed *less* news, but it was less extreme, less ideologically congruent and slightly more reliable — AUDIT, [arXiv 2406.17097](https://arxiv.org/abs/2406.17097)

### Inferences
- For a politics-interested viewer, "engage with politics" risks drawing more partisan bait. Prefer liking and reading specific high-quality sources, and use Lists for political news.
- Client-side reranking is the best-evidenced technique for changing an X feed, but see the policy risk below.

### Gaps
- No Spain-specific audit and no independent audit of the live 2026 Phoenix system were found.

## 8. What can a personal tool do? X API status, pricing and automation rules

### Takeaway
The API is pay-per-use and cheap for reading your own data, but likes and follows were removed from self-serve access in April 2026. X's guidelines forbid automated liking and any browser automation, with permanent suspension as the stated penalty.

### Cited Findings
**Pricing (OFFICIAL STATEMENT, docs read 30 Dec 2026)** — [X API pricing](https://docs.x.com/x-api/getting-started/pricing)
- Pay-per-usage credits, no subscription. Pay-per-use launched 6 Feb 2026 — [Changelog](https://docs.x.com/changelog)
- Reads: posts $0.005 each; users $0.010; lists $0.005; likes, mutes and blocks $0.001.
- "Owned reads" cost $0.001 per item: your own likes, bookmarks, following, muted and blocked accounts, and lists. This requires that you own the developer app.
- Writes: user interaction $0.015; bookmark $0.005; list create $0.010; list manage $0.005; unmute $0.005.
- Cap: 3 million post reads per month.

**What you cannot do on self-serve**
- 16 Apr 2026: "Following, Likes, and Quote-Posts via the API have been removed from all self-serve tiers" — OFFICIAL STATEMENT, [Changelog](https://docs.x.com/changelog)
- Blocking via API is "Enterprise plan only" — OFFICIAL STATEMENT, [API docs index](https://docs.x.com/x-api/llms.txt)
- A mute-account endpoint exists — [Mute User](https://docs.x.com/x-api/users/mute-user). A reverse-chronological home timeline endpoint also exists — [quickstart](https://docs.x.com/x-api/posts/timelines/quickstart/reverse-chron-quickstart)

**Automation rules (OFFICIAL STATEMENT)** — [Developer Guidelines](https://docs.x.com/developer-guidelines)
- "Likes must be directly initiated by the authenticated user." Auto-liking by keyword, hashtag, user or schedule is prohibited, and this explicitly includes browser extensions.
- "Non-API automation (scraping, browser automation) results in permanent suspension."
- No bulk, aggressive or automated following. Automated bookmarking is described as "fine for personal/automated use".

### Inferences
- Lowest-risk design: use the API to read your likes, follows, mutes and lists, build topic Lists, and suggest actions; the user performs likes, follows, "not interested" and muted words by hand on x.com.
- API bookmarking is permitted, but whether an API bookmark enters the Phoenix history is unknown, and bookmarks have no term in the final score.
- A script that clicks "not interested" on x.com would be browser automation under these rules. A display-only extension that hides or reorders posts locally, as in the Science study, does not act on the account, but whether X tolerates it is unverified.

### Gaps
- No API endpoint for For You, "not interested", muted words, Snooze or Custom Timelines was found in the docs index; absence was not exhaustively confirmed.
- Whether pay-per-use accounts can call the mute endpoint was not confirmed.
- X's help-centre Automation Rules page returned 403; the rules above come from the developer guidelines.

## 9. What did the 2023 release say, and what is obsolete?

### Takeaway
The 2023 weights and architecture explain most blog advice still in circulation. For ranking For You in late 2026 they should be treated as superseded.

### Cited Findings
- Weights dated 5 April 2023: like 0.5; repost 1.0; reply 13.5; good profile click 12.0; good click 11.0; click with 2+ minutes' stay 10.0; reply engaged by author 75.0; 50% video playback 0.005; negative feedback -74.0; report -369.0 — OFFICIAL CODE (**obsolete**), [heavy ranker README](https://github.com/twitter/the-algorithm-ml/blob/main/projects/home/recap/README.md)
- In 2023, "negative feedback" pooled "show less often", block and mute into one prediction. In 2026 they are separate — [heavy ranker README](https://github.com/twitter/the-algorithm-ml/blob/main/projects/home/recap/README.md)
- For You averaged 50% in-network and 50% out-of-network in 2023 — OFFICIAL STATEMENT (search summary only), [Twitter Engineering, 2023](https://blog.x.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm)
- Components: SimClusters (communities), TwHIN (knowledge-graph embeddings of users and posts), RealGraph (likelihood of interacting with another user) — OFFICIAL CODE, [the-algorithm README](https://github.com/twitter/the-algorithm/blob/c54bec0/README.md)
- The repo was last updated 3 Sept 2025. Its signals table lists follow, unfollow, mute, block, like, unlike, repost, reply, share, bookmark, click, video watch, "don't like" and report as candidate-sourcing inputs — OFFICIAL CODE, [RETREIVAL_SIGNALS.md](https://github.com/twitter/the-algorithm/blob/c54bec0/RETREIVAL_SIGNALS.md)
- SimClusters survives in the 2026 repo as an out-of-network source. X said in January 2026 it had "eliminated every single hand-engineered feature and most heuristics" — OFFICIAL STATEMENT, [README at aaa167b](https://github.com/xai-org/x-algorithm/blob/aaa167b/README.md)

### Inferences
- Consistent between 2023 and 2026: likes, replies and negative feedback matter. Changed: long dwell and post-reading time matter more, and profile-click optimisation is at zero.

### Gaps
- TwHIN and RealGraph are not listed as components in the 2026 README; whether they still run elsewhere at X is unknown.

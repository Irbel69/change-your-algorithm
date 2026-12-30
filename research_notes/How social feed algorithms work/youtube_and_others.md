# YouTube and other platforms (LinkedIn, Reddit, Threads, Facebook, Bluesky): viewer signals, controls, openness

Compiled 30 December 2026. Scope: how each system responds to VIEWER behaviour, and which platforms a personal "retrain my feed" tool should add.

Labels: **[OFFICIAL]** company statement, help page or API doc. **[COMPANY PAPER]** research paper written by the platform's own engineers (treat as official; peer-review status noted). **[PEER-REVIEWED]** / **[AUDIT]** / **[PREPRINT]** independent research. **[PRESS]**. **[FOLKLORE]** marketing or SEO blog. "Live" = read on 30 Dec 2026, page undated. "Via search extract" = I saw the search engine's extract of the page, not the full page.

## 1. YouTube: which viewer signals count?

### Takeaway
Watch history is the base signal for Home; the video now playing is the main signal for Up Next. Likes, dislikes, surveys, "Not interested", searches and subscriptions modify that. The newest production paper (2026) says YouTube feeds roughly the last few thousand watches, long-form and Shorts together, plus the 50 latest searches, into one user model refreshed about every 24 hours. That makes watches and searches on chosen topics the strongest documented positive levers.

### Cited Findings
**Current official statements**
- [OFFICIAL, live] Home: "our system primarily relies on your watch history". Up Next: "our system uses the video you're currently watching as the main signal". Search: "What you search on YouTube influences future recommendations". Likes, dislikes, "Not interested", "Don't recommend channel" and satisfaction surveys are all listed as inputs — [How YouTube recommendations work](https://support.google.com/youtube/answer/16089387?hl=en)
- [OFFICIAL, live] Shorts "may be catered to viewers based on their watch and search history". Ranking uses the % of viewers who chose to view, average view duration, average % viewed, likes and post-watch surveys, and whether a viewer watches, ignores or clicks "not interested" — [Shorts search & discovery tips](https://support.google.com/youtube/answer/11914225?hl=en&co=YOUTUBE._YTVideoType%3Dshorts)
- [OFFICIAL, live] Time of day and device type are also signals — [Good to know about recommendations](https://support.google.com/youtube/answer/16559651)

**Goodrow post (15 Sep 2021; still the fullest official explanation, but five years old)**
- [OFFICIAL, 2021] Over 80 billion signals. Named: clicks, watchtime, survey responses, sharing, likes, dislikes. Watchtime was added in 2012 — [On YouTube's recommendation system](https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/)
- [OFFICIAL, 2021] "Valued watchtime": only videos rated 4 or 5 stars in surveys count; a model predicts survey answers for people who were not asked — [same](https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/)
- [OFFICIAL, 2021] Weights differ by person: if someone shares every video, their shares count for less — [same](https://blog.youtube/inside-youtube/on-youtubes-recommendation-system/)

**Google/YouTube papers, oldest to newest**
- [COMPANY PAPER, RecSys 2016, architecture outdated] Trained on implicit watches rather than thumbs or surveys, because implicit data is far more plentiful. Uses watch history and search-query history; ranks by expected watch time. The strongest signals describe past interaction with the item and similar items: how many videos watched from this channel, when the user last watched this topic. A video that was recommended but not watched is demoted on the next page load — [Deep Neural Networks for YouTube Recommendations](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45530.pdf)
- [COMPANY PAPER, RecSys 2019, architecture likely superseded] "What to watch next" ranking predicts two groups: engagement (clicks, watches) and satisfaction (likes, dismissals, survey ratings). It also corrects for position bias — [Recommending What Video to Watch Next](https://daiwk.github.io/assets/youtube-multitask.pdf) (third-party copy; DOI 10.1145/3298689.3346997)
- [COMPANY PAPER, preprint, Oct 2025] PLUM: models warm-started from Gemini and working on Semantic IDs (content-derived video codes) are "in production for YouTube recommendations", retrieving both long-form and Shorts. The prompt combines watch history, user features and context-video features — [PLUM, arXiv 2510.07784](https://arxiv.org/pdf/2510.07784)
- [COMPANY PAPER, preprint, Oct 2025] PLUM needed 2.6x (long-form) and 13.2x (Shorts) more distinct videos to cover 95% of its impressions, i.e. it reaches further into niche content. Added to the live system: satisfaction +0.06% long-form, +0.39% Shorts — [same](https://arxiv.org/pdf/2510.07784)
- [COMPANY PAPER, preprint, June 2026; most relevant source for this tool] TokenMinds (Google DeepMind/YouTube) reports being "deployed on 100% of global YouTube traffic for over nine months", feeding retrieval and several rankers for long-form and Shorts — [TokenMinds, arXiv 2606.25147](https://arxiv.org/pdf/2606.25147)
  - Input: "the most recent few thousand watch interactions" interleaved with 50 search queries, plus timestamps and likes/dislikes.
  - User representation refreshed on a 24-hour cadence.
  - It says Shorts have "a stronger feedback loop" than long-form because they are browsed without an explicit click.

**Folklore to avoid**
- [FOLKLORE] Exact weights or retention thresholds quoted by creator blogs. I found no primary source for any numeric weight.

### Inferences
- Priority of actions for a tool: (1) watch chosen-topic videos for real; (2) run chosen-topic searches; (3) avoid or delete off-topic watches; (4) "Don't recommend channel"; (5) "Not interested"; (6) likes and subscriptions as support. The order is my synthesis; YouTube publishes no weights.
- With a window of a few thousand watches, a heavy Shorts user's history could be dominated by Shorts. Deleting that block of history, or pausing history during junk viewing, may work faster than trying to outweigh it.
- A 24-hour refresh suggests judging results over days. Other parts of the system may react faster (the 2016 paper describes up-to-the-second history), so 24 hours is not a hard floor.
- Semantic IDs mean the system generalises by content. A few coherent watches on "AI agents" should plausibly spread to similar videos from unknown channels.

### Gaps
- No official weights for any signal.
- How much a subscription affects Home was not quantified in any source read.
- Whether merely opening a video and leaving counts as negative is not officially stated for long-form.

## 2. YouTube: watch history off, paused or deleted; Shorts versus long-form

### Takeaway
Turning history off and deleting it blanks the Home feed; it does not give a neutral one. Current official text and the 2026 paper both say interests cross between Shorts and long-form. The popular "fully separate histories" claim rests on old statements and blogs.

### Cited Findings
- [OFFICIAL, live] Without enough recent watch history "you won't get video recommendations on the YouTube homepage". Search and the Subscriptions feed still work — [How YouTube recommendations work](https://support.google.com/youtube/answer/16089387?hl=en)
- [PRESS, Aug 2023] This behaviour was announced on 8 Aug 2023 for users with history off and no significant prior history — [9to5Google](https://9to5google.com/2023/08/08/youtube-watch-history-changes/) (via search extract)
- [OFFICIAL, live] Users can remove single videos or searches, pause either history, or delete everything to start fresh. To stop Home recommendations, delete AND turn off watch history — [Manage recommendations](https://support.google.com/youtube/answer/6342839?hl=en)
- [OFFICIAL, live] Past "Not interested" / "Don't recommend channel" feedback can be wiped in My Activity > Other Google activity. A full reset should consider this too — [same](https://support.google.com/youtube/answer/6342839?hl=en)
- [OFFICIAL, live] The app's top bar of feeds, including custom feeds, is hidden when watch history is paused or off — [Explore feeds in the app](https://support.google.com/youtube/answer/18323430?hl=en)

**Shorts and long-form**
- [OFFICIAL, live] "The algorithm aims to understand a viewer's interest across Shorts, long videos, live streams, and posts"; discoveries "inform recommendations across formats" — [Good to know](https://support.google.com/youtube/answer/16559651)
- [COMPANY PAPER, June 2026] One model is trained on interleaved long-form and Shorts watches. "User interests are not isolated by format as nearly half of all users engage with both." Compared with a long-form-only model the measured gains were small: +0.02% to +0.03% on Shorts metrics, up to +0.03% on Home, with larger gains for fresh content — [TokenMinds](https://arxiv.org/pdf/2606.25147)
- [PRESS, about 2022, OUTDATED] A creator liaison said Shorts and long-form watch histories were kept separate for recommendations — [Search Engine Journal](https://www.searchenginejournal.com/youtube-shorts-algorithm-explained-in-qa-format/459513/) (via search extract). Contradicted by the current help page and 2026 paper above.
- [FOLKLORE, 2025-26] "Fully decoupled since late 2025" appears on blogs without a primary source — [example](https://blckalpaca.at/en/knowledge-base/social-media/social-media-algorithms-distribution/youtube-algorithm-shorts-long-form)

### Inferences
- Use "delete junk, keep history on". A permanently paused history removes the main lever and the custom feeds.
- Binge-watching Shorts can plausibly leak into Home topics, and long-form learning videos can help Shorts. The size of the effect for one user is unknown.

### Gaps
- No independent test found of how fast Home recovers after a full history wipe.
- Official text does not say whether deletion removes influence at once from precomputed profiles.

## 3. YouTube: do the controls work? Audits

### Takeaway
They work, but strength depends on method. Mozilla's real-user experiment (2022) found every button prevented under half of unwanted recommendations. A sock-puppet study (ICWSM 2024) found repeated "Not interested" clicks removed about 88% of an unwanted topic from Home but barely touched the video page. No later direct audit of these buttons turned up.

### Cited Findings
**Mozilla, "Does This Button Work?" (published Sept 2022; data Dec 2021 to June 2022)**
- [AUDIT, NGO, not peer-reviewed] 22,722 participants; 567,880,195 recommended videos; randomised groups, each sending a different signal to YouTube through a browser extension — [Report PDF](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf)
- [AUDIT] Unwanted recommendations prevented versus no feedback — [Report PDF](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf)

| Control | Prevented |
|---|---|
| Don't recommend channel | ~43% |
| Remove from watch history | ~29% |
| Dislike | ~12% |
| Not interested | ~11% |

- [AUDIT] The control group's baseline "bad recommendation" rate was only about 2.3%, so these are relative cuts to a small number. "Bad" meant semantically similar to a rejected video, not off-topic in general — [same](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf)
- [AUDIT] Bad-recommendation rates fell as time passed after a rejection. Mozilla suggests an interest estimate that decays when the topic is not watched — [same](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf)
- [AUDIT] In the survey, 39.3% of people who used the controls felt no effect — [same](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf)
- [PRESS, 2022] YouTube disputed the study, saying it does not account for how its systems work — [Engadget](https://www.engadget.com/mozilla-youtube-recommendation-study-080006930.html) (via search extract)

**Liu, Wu & Resnick, "How to Train Your YouTube Recommender to Avoid Unwanted Videos"**
- [PEER-REVIEWED, ICWSM 2024; experiments from 2023 or earlier] Sock puppets watched one topic ("stain"), then used one clean-up method repeatedly ("scrub"). "Not interested" was best, removing about 88% of topic recommendations from Home on average. Neither phase had much effect on video-page recommendations — [arXiv 2307.14551](https://arxiv.org/abs/2307.14551)
- [PEER-REVIEWED] Of 300 US adults, 44% did not know the button existed — [same](https://arxiv.org/abs/2307.14551)

**Other audits**
- [PREPRINT, July 2025] In Shorts, sequences seeded with sensitive political topics (South China Sea, Taiwan election) drifted consistently toward entertainment — [arXiv 2507.04605](https://arxiv.org/abs/2507.04605)
- [PREPRINT, Nov 2026, about 2022 data] In France, agents with no history were shown native creators and politically engaged content more than established journalism, with far-left and far-right figures over-represented — [arXiv 2611.18034](https://arxiv.org/abs/2611.18034)
- [PEER-REVIEWED (accepted CHI '27), Dec 2026; tested Instagram, not YouTube] Of 30 young participants, the younger group's comments meant to push content away were read as engagement and reinforced it; older ones using purpose-built controls succeeded — [arXiv 2612.30589](https://arxiv.org/abs/2612.30589)

### Inferences
- The 11% and 88% figures are compatible. Mozilla measured real, mixed-interest people sending occasional clicks and similarity to one rejected video. The puppets had a single interest and clicked repeatedly on Home. Repetition and focus probably matter; a normal user should expect something in between.
- Up Next follows the current video, so cleaning Home will not clean it. The tool should also turn autoplay off and start sessions from good videos.
- The political-drift finding is a warning against relying on Shorts for politics. Long-form plus subscriptions is the better route.

### Gaps
- No 2025-26 audit repeating the button tests on the Gemini-based system was found, so all effectiveness figures predate it.
- No Spanish or Spanish-politics audit was found.

## 4. YouTube: new controls in 2025-2026, web versus app, and Spain

### Takeaway
Custom feeds built from a typed prompt are the most relevant new control, but the documentation limits them to English in the United States, so do not plan on them in Spain. The Shorts feed limit can be set to zero in the app, though adults can dismiss it.

### Cited Findings
**Custom feeds**
- [OFFICIAL, live] Requires sign-in, watch AND search history on, and device language set to English. Up to 3 feeds free, 8 with Premium. Prompts expire after 30 days of inactivity. Not on tablets. Watches from a custom feed join normal history and "may influence" main Home — [Custom feeds help](https://support.google.com/youtube/answer/17081258?hl=en)
- [OFFICIAL, live] "Available in English in the United States" — [Explore feeds in the app](https://support.google.com/youtube/answer/18323430?hl=en)
- [PRESS] Timeline: tested from late 2025; single "Your custom feed" version in the US by late May 2026 ([wwwhatsnew](https://wwwhatsnew.com/2026/05/29/youtube-feed-personalizado-prompt-ia-2026/), via search extract); multiple Custom Feeds announced 23 Sept 2026 ([TechCrunch](https://techcrunch.com/2026/09/23/youtube-will-let-you-build-your-own-algorithm-with-ai/), via search extract)
- [PRESS, 23 Sept 2026] YouTube did not confirm a launch in Spain or Latin America. This article also calls the feature Premium-only, which the help page contradicts — [Hipertextual](https://hipertextual.com/internet/youtube-custom-feeds-algoritmo-ia/)

**Shorts limits**
- [OFFICIAL, live] App path: You > Settings > Time management > Shorts feed limit, including an option to set it to zero. The reminder can be dismissed or ignored. The page gives app steps only — [Set a Shorts feed limit](https://support.google.com/youtube/answer/16671528?hl=en)
- [FOLKLORE/secondary] Third-party guides date the limit to Oct 2025 and the zero option to April 2026, and say Shorts can still appear in search — [example](https://www.uchetechs.com/2026/11/disable-youtube-shorts.html)
- [OFFICIAL, live] "Show fewer Shorts" exists in the app under a Short's More menu, and can be undone in My Activity — [Manage recommendations](https://support.google.com/youtube/answer/6342839?hl=en)

**Where each control lives** ([Manage recommendations](https://support.google.com/youtube/answer/6342839?hl=en) unless noted; all [OFFICIAL, live])

| Control | Web | Mobile app | TV |
|---|---|---|---|
| Not interested | Yes; "Tell us why" asks already watched / don't like | Yes (inferred, not spelled out in the text I retrieved) | Yes, long-press |
| Don't recommend channel | Yes, on Home and Watch Next | Yes (inferred) | Yes |
| Dislike with reasons | Dislike yes; reasons not documented | Yes, long-form | Not stated |
| Topic chips on Home/watch pages | Yes, on computer | Not stated in this page | Not stated |
| Pause/delete history | Yes, also at myactivity.google.com | Yes | Search history clearing noted |
| Show fewer Shorts | Not documented | Yes | Not stated |
| Shorts feed limit | Not documented | Yes | Not stated |
| Custom feeds (US/English) | Yes | Phones yes, tablets no | Announced as coming ("soon") |

### Inferences
- For Spain the workable set is: history hygiene, chosen-topic searches, "Not interested", "Don't recommend channel", topic chips, and the Shorts limit.
- Web covers nearly everything except Shorts limits, so a browser extension or assisted browser session is a sensible form for a YouTube module, with a one-time phone checklist for Shorts.

### Gaps
- No official list of custom-feed countries beyond the US statement. Not tested from a Spanish account.
- I found no European Commission preliminary finding against YouTube on addictive design (one search only; TikTok and Meta findings did appear).

## 5. LinkedIn

### Takeaway
Since early 2026 LinkedIn's feed is ranked by a sequence model trained on a member's last 1,000 post impressions and what they did with each. Dwell time, likes, comments and shares are the target actions. That makes it responsive to viewer behaviour, but LinkedIn bans automation and offers no API to read the feed.

### Cited Findings
**Signals**
- [COMPANY PAPER, CIKM Nov 2026, peer-reviewed venue] "Feed SR" serves the majority of LinkedIn Feed traffic. Input: the most recent 1,000 impressions within one year of data, interleaved with the actions taken. Feed objectives named: long dwell (time on a post above a threshold that varies by post type) and "contribution" (like, comment or share). Online: +2.10% time spent — [arXiv 2602.12354](https://arxiv.org/pdf/2602.12354)
- [OFFICIAL, 12 Mar 2026] Retrieval uses a fine-tuned LLM matching posts to a profile prompt (headline, title, skills, work history, education, industry, location) plus the sequence of posts positively engaged with. Prompts update within minutes of profile changes or engagement. Ranking uses more than a thousand past interactions — [LinkedIn Engineering](https://www.linkedin.com/blog/engineering/feed/engineering-the-next-generation-of-linkedins-feed)

**360Brew: mostly folklore as a feed explanation**
- [COMPANY PAPER, preprint Jan 2025, WITHDRAWN] A 150B-parameter model claimed to handle 30+ tasks with offline results comparable to production. All versions were removed because the submitter lacked the right to grant the licence — [arXiv 2501.16450](https://arxiv.org/abs/2501.16450)
- [COMPANY PAPER, 2026] An LLM-Ranker tried before Feed SR "never achieved superior online performance over the existing production model"; it struggled with network posts — [arXiv 2602.12354](https://arxiv.org/pdf/2602.12354). The passages I read do not call this LLM-Ranker 360Brew; the link is made by blogs.
- [FOLKLORE] "360Brew now ranks your feed" — [example](https://linkedgrow.ai/blog/linkedin-360brew-algorithm). Not supported by the March 2026 post or the Feed SR paper.

**Controls**
- [OFFICIAL, "last updated 1 year ago"] Top (default) or Recent sort. Recent is reverse-chronological from people you follow, without personalisation. It can be saved as a permanent preference; steps are given for desktop only. The page describes different behaviour in the EEA: Most recent shows all updates from your network in reverse-chronological order — [Sort your feed](https://www.linkedin.com/help/linkedin/answer/a1480504)
- [OFFICIAL] Post menu > "I don't want to see this" > "I'm not interested in this topic". The "Hide political content" toggle is US and English only — [Political content help](https://www.linkedin.com/help/linkedin/answer/a1675561/choose-if-you-want-to-see-less-political-content-in-your-linkedin-feed?lang=en-us&intendedLocale=en) (via search extract)
- [FOLKLORE/secondary, 2026] A "seems like AI slop" option was added to posts in mid-2026 — [example](https://personaxpand.com/blog/linkedin-algorithm) (not confirmed on a LinkedIn page)

**API and automation**
- [OFFICIAL, updated 3 June 2026] Self-serve permissions: sign-in, email, and `w_member_social` (post, comment and like as the member). No self-serve permission reads the feed or activity history — [Getting access](https://learn.microsoft.com/en-us/linkedin/shared/authentication/getting-access)
- [OFFICIAL, live] Crawlers, bots, browser extensions and AI agents that copy data or automate activity are not permitted. Consequence: restricted functionality or account restriction — [Prohibited software](https://www.linkedin.com/help/linkedin/answer/a1341387)

### Inferences
- Best manual levers: edit the headline and skills toward ML/AI (updates retrieval within minutes), dwell on good posts, scroll past the rest quickly, comment or like on topic.
- Safe tool design is coaching only: a checklist, links to people to follow, and a reminder to set Recent. No automated scrolling or clicking.
- Likes on LinkedIn are visible to a professional network, so engagement-based retraining has a social cost.

### Gaps
- No audit found of whether LinkedIn's "not interested" works. No official DSA parameter list found.

## 6. Reddit

### Takeaway
Reddit is the easiest feed to control, because the Following tab removes recommendations and shows only what you joined. It has also just become the worst for new API projects: RSS ended on 13 Nov 2026, new API requests reportedly closed on 31 Oct 2026, and public API access ends in March 2027.

### Cited Findings
**Signals**
- [OFFICIAL, live] For You mixes joined communities with recommendations. Inputs: the content (votes, comment history), your activity on the platform, joined communities, and account and location settings; machine learning picks communities you have not joined — [Reddit's approach to recommendations](https://support.reddithelp.com/hc/en-us/articles/23511859482388-Reddit-s-Approach-to-Content-Recommendations), [What are feed recommendations?](https://support.reddithelp.com/hc/en-us/articles/4402284777364-What-are-feed-recommendations) (via search extracts; direct fetch blocked)
- [OFFICIAL, live] Following shows only joined communities and followed users. Its Best sort is still personalised (account age, what you upvote or comment on) — [r/all, r/popular, news and home](https://support.reddithelp.com/hc/en-us/articles/360043043552-What-s-the-difference-between-r-all-r-popular-news-and-my-home-feed) (via search extract)

**Controls**
- [OFFICIAL, Nov 2026] For You / Following tabs began rolling out on 27 Oct 2026 to all users and regions on iOS, Android and reddit.com — [Changelog, 10 Nov 2026](https://support.reddithelp.com/hc/en-us/articles/55472297340308-Changelog-November-10-2026) (via search extract)
- [PRESS, 28 Oct 2026] The app opens on For You first, then on whichever tab was used last — [Engadget](https://www.engadget.com/2299618/reddit-is-adding-a-for-you-feed-for-recommendations/)
- [Secondary, agency blog citing Reddit's 10 Dec 2026 changelog] New X on posts = hide and show less of that topic, with options to snooze a community for 30 days or stop recommending it; rolling out globally on all platforms. The old "Show recommendations in home feed" toggle was removed from the help pages on 7 Dec 2026 — [The Reddit Marketing Agency](https://www.theredditmarketingagency.com/post/every-change-in-reddit-s-december-2026-changelog-and-what-it-means-for-brands). At least one December guide still describes the toggle as present — [Lowlight](https://www.getlowlight.app/blog/reddit-without-for-you) (via search extract)

**API**
- [PRESS, 30 Sept 2026] RSS support ends 13 Nov 2026; approved apps must register before 12 Jan 2027 or lose access; public API access ends March 2027. No personal-use exception is mentioned — [TechCrunch](https://techcrunch.com/2026/09/30/reddit-is-killing-rss-feeds-ending-public-api-access-because-of-ai-bots/)
- [Secondary, several developer blogs] New access requests stopped on 31 Oct 2026, and no personal-script exemption was found — [example](https://redditcommentexporter.com/reddit-api-shutdown/) (via search extract)
- **Error to avoid:** Wikipedia says the public API closes in November 2026 — [Reddit API controversy](https://en.wikipedia.org/wiki/Reddit_API_controversy). Its own cited TechCrunch article says March 2027; November was RSS.

### Inferences
- Reddit needs setup, not retraining: join chosen communities, leave the others, use Following with New or Top. A tool can deliver this as a one-time curated list with links.
- Do not build on Reddit's API or RSS.

### Gaps
- Could not open Reddit's own changelog or developer announcement (HTTP 403).
- No independent audit of Reddit's "show less" was found.

## 7. Threads

### Takeaway
Threads has the most direct topic control of the text platforms (Dear Algo, Your Algo), but neither launch list includes Spain or any EU country, and effects last seven days at most.

### Cited Findings
- [OFFICIAL, Feb 2026] Dear Algo: a PUBLIC post starting "Dear Algo" plus topics to see more or less; adjusts the feed for three days; other people's requests can be reposted. Available in the US, New Zealand, Australia and the UK — [Meta newsroom](https://about.fb.com/news/2026/02/threads-dear-algo/)
- [OFFICIAL, June 2026] Your Algo: private version; choose one, three or seven days. Rolling out in the US, Canada, UK, Australia and New Zealand — [Meta newsroom](https://about.fb.com/news/2026/06/meta-launching-new-features-500-million-monthly-threads-users/) (via search extract)
- [Secondary, 2026] An agency article notes that the EU is on neither list — [Prichard](https://prichard.hu/en/blog/meta-your-algorithm-feed-controls) (via search extract)
- [OFFICIAL, 7 Jan 2025] Meta said it would phase political content back into Facebook, Instagram and Threads with a personalised approach and more controls. This supersedes the 2024 default that restricted political recommendations. No geographic scope is given for that part — [Meta](https://about.fb.com/news/2025/01/meta-more-speech-fewer-mistakes/)
- [Secondary, 2026] The official API covers publishing, replies and keyword search. Public keyword search needs an approved permission; most guides give a limit of 2,200 queries per 24 hours, though one gives 500 per 7 days — [example](https://quarralabs.com/guides/threads-api-keyword-search/) (via search extract)

### Inferences
- If Your Algo reaches Spain, it becomes a natural recurring task: re-enter chosen topics every seven days. Until then, only ordinary engagement and the Following feed are available.
- Threads and Instagram are both Meta products, so work done for Instagram may partly carry over in tool design. Whether signals carry over between the two apps was not checked.

### Gaps
- Meta's Threads ranking-explainer page exists ([Transparency Center](https://transparency.meta.com/features/explaining-ranking/ig-threads-feed/)) but its body did not load, so the official signal list is not captured here.
- No source confirmed or excluded a like or follow endpoint in the Threads API.
- Current state of the political-content setting in Spain not verified.

## 8. Facebook (brief)

### Takeaway
Facebook added typed topic control in October 2026, but Meta gave no country list. It adds little for these topics.

### Cited Findings
- [OFFICIAL, 13 Oct 2026] "Your algorithm": add and manage topics for Feed and Reels from a post's three-dot menu. After "Interested" / "Not interested", Facebook may ask for free-text detail. LLMs combine this with likes, comments and watching. Recommendations can adapt within the same session. No countries or languages are given — [Meta newsroom](https://about.fb.com/news/2026/10/introducing-your-algorithm-facebook/)
- [PRESS, Oct 2026] Not available on an India-based test account — [MediaNama](https://www.medianama.com/2026/10/223-facebook-your-algorithm-natural-language-prompts/) (via search extract)
- [PRESS] A Spanish-market outlet says there is no confirmed date for Spain — [Movilforum](https://en.movilforum.com/Facebook-launches-its-new-algorithm;-tell-it-in-your-own-words-what-you-want-to-see./) (via search extract)

### Gaps
- Availability in Spain and personal-feed API access were not verified. No claim is made here that a feed API exists.

## 9. Bluesky

### Takeaway
Bluesky is the only platform where retraining is optional: you can write, host and pin your own ranking algorithm through an open API. Its weakness is content supply, not control.

### Cited Findings
- [OFFICIAL, live] A feed generator is a small web service. It receives a request, returns a list of post URIs, and Bluesky fills in the content. It needs HTTPS on port 443. It can be personalised, in which case the user's signed token should be validated — [feed-generator README](https://raw.githubusercontent.com/bluesky-social/feed-generator/main/README.md)
- [OFFICIAL, live] The protocol defines explicit viewer signals sent to a feed: `requestMore`, `requestLess`, `interactionSeen`, clickthroughs (item, author, reposter, embed), like, repost, reply, quote, share — [lexicon defs.json](https://raw.githubusercontent.com/bluesky-social/atproto/main/packages/api/lexicons/app/bsky/feed/defs.json)
- [OFFICIAL, live] Anyone can send these through `app.bsky.feed.sendInteractions` — [lexicon](https://raw.githubusercontent.com/bluesky-social/atproto/main/packages/api/lexicons/app/bsky/feed/sendInteractions.json). A public API call on 30 Dec 2026 returned `acceptsInteractions: true` for the official Discover feed — [API response](https://public.api.bsky.app/xrpc/app.bsky.feed.getFeedGenerator?feed=at://did:plc:z72i7hdynmk6r22z27h6tvur/app.bsky.feed.generator/whats-hot)
- [PRESS, May 2024] "Show more like this" / "Show less like this" on Discover arrived with v1.81 — [Gigazine](https://gigazine.net/gsc_news/en/20240510-bluesky-discover-feed-custom/) (via search extract)
- [OFFICIAL, 31 Oct 2025] A private "dislike" was to be tested soon to personalise Discover and other feeds — [Bluesky blog](https://bsky.social/about/blog/10-31-2025-building-healthier-social-media-update). Full launch not confirmed.
- [OFFICIAL, Jan 2026] Bluesky was building a dedicated Discover team and exploring topic tags — [Bluesky blog](https://bsky.social/about/blog/01-26-2026-whats-next-at-bluesky) (via search extract)
- [PRESS, June 2026] An Interests setting lets users pick topics to see more of — [TechCrunch](https://techcrunch.com/2026/06/17/social-medias-next-evolution-user-controlled-algorithms/)
- [PRESS, Mar 2026] Attie builds custom feeds from plain-language descriptions. At launch it was invite-only and its feeds stayed inside the Attie app — [TechCrunch](https://techcrunch.com/2026/03/28/bluesky-leans-into-ai-with-attie-an-app-for-building-custom-feeds/) (via search extract)

### Inferences
- A personal feed generator filtering the chosen five topics is a small project with no policy conflict seen in the docs, and a good place to prototype the tool's topic classifier.
- `sendInteractions` lets a tool programmatically send "more/less like this" to Discover for the user's own account. Not tested here.

### Gaps
- Discover's ranking formula was not found in an official source.
- Volume and quality of Spanish-politics or economy posts on Bluesky was not measured.
- Current rate limits could not be read (page body did not load). Attie's status after March 2026 is unknown.

## 10. Which official APIs let an individual act on their own account?

### Takeaway
Only YouTube and Bluesky are useful. YouTube's API can like, dislike, subscribe, search and build playlists, but cannot read or edit watch history, read Home, or press "Not interested". Those need the web interface, where YouTube's developer policies forbid scraping by API clients.

### Cited Findings
**YouTube Data API v3**
- [OFFICIAL, live] Default 10,000 units/day for most methods. Since 1 June 2026, separate buckets: `search.list` 100 calls/day and `videos.insert` 100 calls/day. Costs: `videos.rate` (like/dislike) 50, `subscriptions.insert`/`delete` 50, `playlistItems.insert` 50, most list calls 1. Resets at midnight Pacific — [Quota costs](https://developers.google.com/youtube/v3/determine_quota_cost), [Revision history](https://developers.google.com/youtube/v3/revision_history?hl=en). **Outdated elsewhere:** many guides still say search costs 100 units.
- [OFFICIAL] Watch history and Watch Later have not been retrievable since Sept 2016, and playlist insert/delete support for them was fully deprecated on 9 Sept 2020 — [Revision history](https://developers.google.com/youtube/v3/revision_history?hl=en)
- [OFFICIAL] `relatedToVideoId` (related videos) stopped working on 7 Aug 2023 — [Revision history](https://developers.google.com/youtube/data/revision_history) (via search extract)
- [OFFICIAL, live] Policies: no automating or triggering views, likes, dislikes etc. without the user's specific, express prior consent; actions must be "clearly initiated by the user"; no scraping of YouTube applications; no undocumented APIs; most stored data refreshed or deleted within 30 days; no exemption for personal projects seen — [Developer policies](https://developers.google.com/youtube/terms/developer-policies)
- [OFFICIAL, live] An external Google app left in "Testing" status gets refresh tokens that expire in 7 days, so a personal tool would need weekly re-login — [Google OAuth docs](https://developers.google.com/identity/protocols/oauth2)

**Comparison** (sources in the sections above)

| Platform | Like via API | Follow/subscribe via API | Read own history | Read own feed | Build own feed |
|---|---|---|---|---|---|
| YouTube | Yes | Yes | No | No Home endpoint found | Playlists only |
| Bluesky | Yes* | Yes* | Own records are open* | Yes* | Yes, any algorithm |
| LinkedIn | Yes (`w_member_social`) | Not self-serve | Not self-serve | No | No |
| Reddit | Ending March 2027 | Ending March 2027 | Ending March 2027 | Ending March 2027 | No |
| Threads | Not verified | Not verified | Not verified | Not verified | No |
| Facebook | Not verified | Not verified | Not verified | Not verified | No |

*Bluesky's like/follow/read cells rest on my general knowledge of the AT Protocol. Only feed building and `sendInteractions` were checked in documentation for this note.

### Inferences
- 10,000 units at 50 each allows up to 200 likes or subscriptions a day, far more than a personal tool needs. The 100 searches/day limit is also ample.
- API searches should not be assumed to enter the account's search history. No source says they do. Searches meant to train the feed should be made in the normal interface.
- Watch-based retraining cannot be done through the API. Fake or background viewing would also conflict with the "clearly initiated by the user" principle; helping the user watch real, good videos avoids the problem.
- Best YouTube design: use the API to find videos, fill a "retrain" playlist and subscribe to vetted channels with one-click consent; have the user watch that playlist; use guided web steps for history deletion and "Not interested".

### Gaps
- YouTube's general Terms of Service on automated access by an account's own user were not reviewed, only the API developer policies.

## 11. Ranking: which to add

### Takeaway
Add YouTube first and Bluesky second. Treat LinkedIn as a guided checklist and Reddit as a one-time setup. Defer Threads until its topic control reaches Spain, and skip Facebook.

### Cited Findings
- The facts behind each score are cited in sections 1 to 10. The scores are my judgement, not sourced data.

### Inferences
Scores 1 (poor) to 5 (strong):

| Rank | Platform | Topic value | Controllability | Feasibility | Total | Verdict |
|---|---|---|---|---|---|---|
| 1 | YouTube | 5 | 4 | 4 | 13 | Build a full module |
| 2 | Bluesky | 3 | 5 | 5 | 13 | Build a custom feed; small, clean project |
| 3 | Reddit | 4 | 5 | 2 | 11 | One-time setup guide, no API |
| 4 | LinkedIn | 4 | 3 | 2 | 9 | Coaching checklist only |
| 5 | Threads | 3 | 2 in Spain (4 where Your Algo exists) | 2 | 7 | Recheck when Your Algo reaches the EU |
| 6 | Facebook | 2 | 2 | 1 | 5 | Skip |

- **YouTube over Bluesky on the tie:** it is where addictive Shorts and high-value long-form compete in one account, so retraining removes more harm and adds more good. It also has the best evidence on what works.
- **Bluesky** gives complete control but probably thinner coverage of Spanish politics and economy (not measured).
- **Reddit** ranks above LinkedIn because switching to Following solves most of the problem in minutes with no policy risk.
- **LinkedIn** is strong for ML and AI agents and weaker for politics. Its explicit ban on extensions and AI agents that automate activity is the deciding limit.
- What would change the ranking: Custom Feeds or Your Algo launching in Spain; a Reddit personal-use API route; evidence that Bluesky's Spanish-language coverage is strong or weak.

### Gaps
- Topic value was scored from general knowledge of each platform, not measured. A one-week sample of each feed on the user's own accounts would settle it.
- No feature availability was tested from a Spanish account.

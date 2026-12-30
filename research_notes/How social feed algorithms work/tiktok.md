# TikTok For You feed: how a viewer changes it (state of play, 30 December 2026)

Labels: **[OFFICIAL]** TikTok or EU institution · **[LEAKED/COURT]** · **[AUDIT]** peer-reviewed or academic preprint · **[PRESS]** · **[FOLKLORE]** marketing blogs, no primary source.
TikTok help pages were read live on 30 Dec 2026 in the Spanish-language version served to an EU connection. They carry no publication date, so "current as of 30 Dec 2026" means "this is what the page said that day". Quotes from them are my translations. No logged-in account was tested.

**Bottom line for the tool**
1. Watch time is the lever that matters most. The European Commission, which had TikTok's internal documents, says the algorithm puts viewing time above "Not interested" (Nov 2026, preliminary).
2. To remove a topic: never watch it, mark "Not interested", add keyword filters. Skipping alone is weaker. No control is documented as permanently erasing a topic.
3. To add a topic: search for it, then fully watch about 25 results, then keep watching it in For You. Audits see shifts within roughly 65-200 videos.
4. On tiktok.com, watching and search clearly work. Likes and follows made there may not be recorded properly (2025 audit), and most controls are documented for the app only.

## Which signals are used, and how much does each weigh?

### Takeaway
TikTok officially names the signals but publishes no numeric weights. It says interactions, including watch time, generally outweigh other factors. Academic audits disagree on order: 2022-2024 studies put follows and likes first, while the newest direct test (data from 2025) puts watch time first. The Commission's November 2026 findings also point to watch time.

### Cited Findings

**Official disclosure**
- [OFFICIAL, live 30 Dec 2026] For You inputs: (a) user interactions: content you like, share, comment on, watch in full or skip, plus accounts you follow; (b) content information: sounds, hashtags, view counts, country of publication; (c) user information: device settings, language, location, time zone, device type. "For most users, user interactions, which may include time spent watching a video, generally carry more weight than other factors." Factor importance "can change over time" — [TikTok Help Centre, How TikTok recommends content](https://www.tiktok.com/support/faq_detail?id=7655285288050104852)
- [OFFICIAL, live Dec 2026] The transparency page says the system predicts several interactions, then combines the prediction scores into one overall score per video. Predicted interactions include: like, share, comment, mark "Not interested", follow the author or visit their profile, finish, skip or favourite a video, spend a certain time viewing, tap the soundtrack. So "Not interested", skip and favourite are modelled outcomes — [TikTok Transparency, recommendation system](https://www.tiktok.com/transparency/en/recommendation-system/)
- [OFFICIAL, 18 Jun 2020, OLD but still online] The only relative-weight statement of its kind: finishing a longer video from beginning to end is a strong indicator and gets more weight than a weak one such as viewer and creator sharing a country. Device and account settings get lower weight because users do not actively express them as preferences. Your first likes, comments and replays start the first round of recommendations — [TikTok Newsroom 2020](https://newsroom.tiktok.com/how-tiktok-recommends-videos-for-you?lang=en)
- [OFFICIAL, live Dec 2026] Collaborative filtering is used: if people with similar likes also liked videos 4 and 5, you may get them — [TikTok Help Centre](https://www.tiktok.com/support/faq_detail?id=7655285288050104852)

**European Commission (based in part on TikTok internal data and documents)**
- [OFFICIAL, 6 Nov 2026, PRELIMINARY] "The algorithm prioritises showing users content based on viewing time, over their choice to see less of certain content." Repeated watching or liking is read as a positive sign of interest, even for harmful content — [Commission IP/26/2361](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2361)

**Leaked and court material**
- [LEAKED, NYT Dec 2021, OLD] The internal document "TikTok Algo 101" gives a simplified score: Plike × Vlike + Pcomment × Vcomment + Eplaytime × Vplaytime + Pplay × Vplay (P/E = predicted probability or expected value, V = value assigned to that action). TikTok confirmed it was authentic. The document says the real equation is much more complicated — [Gizmodo on the NYT report](https://gizmodo.com/leaked-tiktok-doc-reveals-its-obvious-secret-to-an-addi-1848166901), [Popular Science](https://www.popsci.com/technology/tiktok-algorithm/)
- The values of V were not found in any coverage. Anyone quoting numbers for them has no source I could trace.

**Audits: the ranking conflict**

| Study | Data | Method | Ranking found |
|---|---|---|---|
| Boeker & Urman, WWW 2022 | Jun-Aug 2021 | Web bots | Follow > view rate > like; location > language |
| Vombatkere et al., WWW 2024 | 347 real users, views Jul 2020-Feb 2022 | Data donation | Follow and like "high", watch % "medium", early skipping "low" |
| Mosnar et al., SIGIR 2025 | Early 2025 | Web bots | Watch > follow > like |

- [AUDIT] Sources: [Boeker & Urman](https://arxiv.org/abs/2201.12271), [Vombatkere et al.](https://arxiv.org/pdf/2403.12410), [Mosnar et al.](https://arxiv.org/pdf/2504.18140)
- [AUDIT, 2024] Vombatkere compared the least- and most-personalised quartiles of users. Mean watch percentage 84% vs 93% (p=0.03); share of videos liked 3% vs 14% (p≈10^-5); share of feed from followed accounts 2% vs 30% (p≈10^-14); skipped within 1 second 9% vs 11% (p=0.14, not significant). This is correlation, and the framework's own labels use likes and follows, so it partly favours those factors — [Vombatkere et al.](https://arxiv.org/pdf/2403.12410)
- [AUDIT, 2025] Watching under 100% of a video had little effect. 200% was only slightly stronger than 100%. 400% (repeated looping) had a strong effect — [Mosnar et al.](https://arxiv.org/pdf/2504.18140)
- [AUDIT, 2025] Likes first produced broader exploration, then after roughly 1,000 videos overtook watching in the share of on-topic videos. The authors warn this may be biased by the web-interface problem described in the last section — [Mosnar et al.](https://arxiv.org/pdf/2504.18140)
- [AUDIT, 2025] Changing the evaluation metric can reverse findings, and one-off audit results "often hold only in the short term" — [Mosnar et al.](https://arxiv.org/pdf/2504.18140)

**Folklore to reject**
- [FOLKLORE] Point tables ("share = X points, rewatch = Y points") and fixed completion thresholds have no TikTok, leaked or academic source that I found. Do not build scoring on them.

### Inferences
- Treat watch time as the primary actuator and explicit actions as reinforcement. The official text, the Commission and the newest audit all agree with this; the older follow-first studies use 2020-2021 data.
- Lingering on junk is a positive vote, so a tool must leave unwanted videos fast.

### Gaps
- No published weights for any signal. No found audit isolates shares, comments or favourites. The effect size of device type is unknown.

## Do passive views and searches count, or only explicit interactions?

### Takeaway
Passive views definitely count and can personalise a feed alone. A search by itself appears weak or short-lived. Search followed by fully watching results is a proven way to seed a topic.

### Cited Findings
- [AUDIT, data Mar-Apr 2025, published May 2026] With no likes, comments, follows or shares, bots that only watched on-topic videos and skipped the rest reached 44.5% cooking (baseline 8.5%), 44.5% sports betting (baseline 1.5%) and 38% fitness (baseline 1.5%) over 200 For You videos, after first watching 25 videos from search — [Kaplan et al., ICWSM 2026](https://arxiv.org/html/2605.10690v1)
- [AUDIT, Sept 2025 and Jan 2026] Another team seeds by searching, then fully watching, liking and bookmarking 25 matching videos. They report preliminary tests confirming that 25 videos over one day is enough to build the profile. They then wait one day — [Pecher et al., UMAP 2026](https://arxiv.org/pdf/2603.20723v1)
- [AUDIT, Apr 2026, preprint; France, Italy, Sweden; tiktok.com] After short bursts of harmful-keyword searches, search results were 35-56% harmful, but the For You feed measured straight afterwards returned to within a few points of its earlier level. Search alone did not carry over. Caveat: harmful topics may be specially dampened — [preprint 2608.17583](https://arxiv.org/pdf/2608.17583)
- [OFFICIAL, 2020, OLD] TikTok said following accounts and exploring hashtags, sounds and trending topics in the then-Discover tab also refine For You — [TikTok Newsroom 2020](https://newsroom.tiktok.com/how-tiktok-recommends-videos-for-you?lang=en)
- [OFFICIAL, live Dec 2026] The current help page does not list searches among its examples of For You inputs — [TikTok Help Centre](https://www.tiktok.com/support/faq_detail?id=7655285288050104852)

### Inferences
- "Search → open → watch to the end" is the best-supported seeding recipe. Typing queries without watching is not.

### Gaps
- No study found isolates a benign search with zero watching. TikTok's current statement on whether search queries feed For You was not found.

## How fast does the feed specialise, and how far?

### Takeaway
Noticeable specialisation usually takes tens to about 200 videos, i.e. well under a couple of hours. The ceiling in audits is roughly 40-80% on-topic depending on how strongly the bot engages. Politics is easy to amplify; easy entertainment crowds out serious topics.

### Cited Findings

**System design**
- [PEER-REVIEWED/COMPANY PAPER, Sept 2022] ByteDance's Monolith trains online on real-time data. Sparse parameters (the user/item embeddings) sync to serving at minute-level intervals; dense parameters sync daily. It uses expiring IDs for inactive features, and states that user data is non-stationary ("concept drift"). In a live **Ads** test, online training beat batch training by about 14-18% AUC per day — [Monolith, arXiv 2209.07663](https://arxiv.org/abs/2209.07663)
- Caveat: the paper names BytePlus Recommend, not TikTok. Applying it to today's For You feed is inference.

**Measured speed**
- [PRESS, WSJ Jul 2021, OLD] A bot that only lingered on or rewatched sad videos was at about 93% sadness/depression content; its interest took shape after 224 videos, about 36 minutes of watching. TikTok said the bots did not represent human behaviour and that much of the remaining 7% is there for diversity — [9to5Mac summary](https://9to5mac.com/2022/12/20/how-tiktoks-algorithm-works/), [Tubefilter](https://www.tubefilter.com/2021/07/21/tiktok-recommendation-algorithm-wall-street-journal-guillaume-chaslot/)
- [AUDIT, Mar 2025] Bots that liked, rewatched and followed on every match saw amplification begin after a mean of 65.7 videos (gaming), 140 (food) and 93.2 (both interests), typically within 200 videos, "roughly 1.5 hours". On-topic content was less popular (fewer likes) and longer. US-located accounts, two topics only — [Baumann et al.](https://arxiv.org/pdf/2503.20231)
- [AUDIT, 2024] Among 347 real users, TikTok exploited known interests in about 30-50% of the first 1,000 videos. The rest was not attributable to personalisation in their framework — [Vombatkere et al.](https://arxiv.org/pdf/2403.12410). A 2025 re-test got about 36% — [Mosnar et al.](https://arxiv.org/pdf/2504.18140)
- [COURT, 2024] An internal TikTok document reportedly said users are placed into "filter bubbles" after 30 minutes in one sitting; an employee who followed sadness-themed accounts got there in about 20 minutes — [NPR/OPB, 11 Oct 2024](https://opb.org/article/2024/10/11/tiktok-knows-its-app-is-harming-kids-new-internal-documents-show)
- [COURT, 2024] The 260-video figure: Kentucky's complaint says TikTok determined that 260 videos is when a habit forms, reachable in under 35 minutes. **This is a habit/addiction threshold, not a measure of how fast the algorithm learns you.** TikTok says the complaint cherry-picks quotes and uses outdated documents — [NPR/OPB](https://opb.org/article/2024/10/11/tiktok-knows-its-app-is-harming-kids-new-internal-documents-show)

**Politics versus entertainment (most relevant to this user)**
- [AUDIT, Sept 2025-Jan 2026; US-located accounts; Chrome on tiktok.com; up to 1 hour/day for 9-15 days] — all from [Pecher et al.](https://arxiv.org/pdf/2603.20723v1):
  - Seeded with US politics only: political content rose to about 60-80% of the feed after the first day, while cooking stayed around 25%.
  - Seeded with cooking **and** a serious topic equally: cooking "completely dominated", with almost no serious videos. Re-seeding the serious topic on day 3 had minimal effect.
  - Climate and vaccine topics were neutralised over time in favour of cooking.
  - About 80% on-topic looked like a ceiling, and exploration dips to about 20% on-topic appeared near days 3 and 6.

### Inferences
- Expect an initial shift in one or two sessions and stabilisation over about one to two weeks. A sudden off-topic day is normal exploration, not failure.
- Keep interacting with zero entertainment during retraining, because one easy interest can swallow the feed.
- An old, heavily trained account may move more slowly than the new accounts used in these audits.

### Gaps
- No audit found for Spain, Spanish politics, machine learning, AI agents or economics. Supply of good Spanish-language videos on these is unmeasured.
- No study of how long it takes to retrain a real, multi-year account.

## How do you make a topic disappear? Which controls exist and do they work?

### Takeaway
Use "Not interested" plus immediate skipping plus keyword filters. "Not interested" beats skipping in tests but is inconsistent, and the topic returns if you start watching it again. Sliders only reduce, never eliminate. The EU regulator preliminarily considers these controls ineffective.

### Cited Findings

**What each control officially does (live 30 Dec 2026 unless dated)**

| Control | What it does | Limits |
|---|---|---|
| Not interested | "We will show you fewer similar posts" | No strength or duration stated |
| Hashtag filter from a video | Not interested → Details → pick that video's hashtags | App steps only |
| Keyword filters | Remove videos containing words/hashtags; choose which feeds; optional AI synonyms | Help page says up to **100**; some words cannot be filtered |
| Manage topics | Slider per topic: more or less | For You only; takes "some time"; cannot eliminate |
| Refresh your For You feed | Replaces recommendations with popular content, then relearns | Irreversible; does not touch Following, profile, inbox or ads |
| Why this video | Shows a reason; shortcut to the settings above | Reasons shown to be unreliable |
| Personalised feeds off (EU) | For You becomes "Popular": regional and global hits | Keeps recording your interactions |

- [OFFICIAL] Sources for the table: [Not interested](https://www.tiktok.com/support/faq_detail?id=7636670088171035157), [keyword and hashtag filters](https://www.tiktok.com/support/faq_detail?id=7543604779394832952), [AI synonym option](https://www.tiktok.com/support/faq_detail?id=7655285288050104852), [Manage topics](https://www.tiktok.com/support/faq_detail?id=7636676986101996052), [Refresh](https://www.tiktok.com/support/faq_detail?id=7543604772348271109), [For You / Why this video](https://www.tiktok.com/support/faq_detail?id=7581820706028296760), [Personalisation settings](https://www.tiktok.com/support/faq_detail?id=7543604773367536184)
- **Keyword limit conflict.** [OFFICIAL, 3 Jun 2025] TikTok announced it would double the limit to 200 "in the months to come" — [TikTok Newsroom Ireland](https://newsroom.tiktok.com/en-ie/ie-for-you-feed-controls). The help page still said 100 on 30 Dec 2026. Design for 100 and check the app.
- **Manage topics.** [OFFICIAL, Jun 2025] "Over 10 popular topics"; "these settings won't eliminate any topics entirely" — [TikTok Newsroom Ireland](https://newsroom.tiktok.com/en-ie/ie-for-you-feed-controls). [PRESS] Named topics include current affairs, sports, travel, humour, dance and food — [TechCrunch, Aug 2024](https://techcrunch.com/2024/08/30/tiktoks-new-manage-topics-tool-gives-you-more-control-over-your-for-you-feed-heres-how-to-use-it); also nature, fashion and beauty, pets — [Engadget, Jun 2025](https://www.engadget.com/social-media/tiktok-is-making-it-easier-to-control-what-is-and-isnt-in-your-for-you-feed-175301931.html). "Current affairs" is the closest to politics/news. No AI, technology or economy slider was found.
- **AI-generated content slider.** [OFFICIAL, Nov 2025] TikTok said it would "start testing" one inside Manage topics in the coming weeks — [TikTok Newsroom UK](https://newsroom.tiktok.com/more-ways-to-spot-shape-and-understand-ai-generated-content?lang=en-GB). It limits AI-made videos; it is not a "show me videos about AI" control. Availability in Spain not confirmed.
- **STEM feed.** [OFFICIAL, Nov 2024] A separate tab, not a For You setting. Default-on was announced for the UK, Ireland, US and Canada; the European rollout was to add local languages including Spanish — [TikTok Newsroom](https://newsroom.tiktok.com/tiktok-stem-feed-now-available-to-all-users-by-default?lang=en-GB). A Spanish launch was announced for April 2024 — [TikTok Newsroom Spain](https://newsroom.tiktok.com/tiktok-lanza-un-feed-dedicado-a-contenidos-stem-en-toda-europa?lang=es). Current default for Spanish adults not verified.
- **Non-personalised feed.** [OFFICIAL] The help page says it is available only in the EU and Kazakhstan (another TikTok page says EEA, UK and Switzerland). While it is off, "your interactions with content will continue to be taken into account in your preferences" if you switch back — [settings page](https://www.tiktok.com/support/faq_detail?id=7543604773367536184), [how TikTok recommends](https://www.tiktok.com/support/faq_detail?id=7655285288050104852)

**Does it work? Evidence**
- [AUDIT, data Mar-Apr 2025; Android app; 15 runs] "Not interested" usually beat skipping. In one cooking experiment, on-topic share was 30.5% if watching continued, 16% with skipping (-47.5%), 4.75% with "Not interested" (-84.4%), statistically the same as a non-personalised account. But skipping did as well as the button in 2 of 5 runs for cooking and fitness and 1 of 5 for betting — [Kaplan et al.](https://arxiv.org/html/2605.10690v1)
- [AUDIT, same study] Relapse when the account **resumed watching** the topic: after skipping, 5/5 cooking, 4/5 fitness, 2/5 betting; after "Not interested", 2/5, 2/5, 1/5. So the button leaves a somewhat more durable mark — [Kaplan et al.](https://arxiv.org/html/2605.10690v1)
- Caution: the university's news item says topics return "within minutes" once users stop clicking — [Northeastern, 9 Jun 2026](https://news.northeastern.edu/2026/06/09/tiktok-not-interested-algorithm-control/). In the paper, the relapsing accounts were actively watching the topic again. It did not test someone who stops clicking but keeps skipping.
- [OFFICIAL, 6 Nov 2026, PRELIMINARY] Control tools "do not effectively enable users to control the content"; "Not interested" "may not be enough to change the content feed" — [Commission IP/26/2361](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2361)
- [AUDIT, qualitative, 2025] Keyword filters did stop the specified words, but users still saw the same genre under unblocked hashtags. In another 2025 study, most participants thought "Not interested" was ineffective or inconsistent — both quoted in [Panoptykon review, Feb 2026](https://en.panoptykon.org/sites/default/files/2026-03/-27.02.2026-panoptykon-breaking-the-loop-ke-brief.pdf)
- [PRESS/ANALYSIS, Nov 2026] TikTok's own 2025 DSA report counts 2.62 million EU users of keyword filters in March 2025 (about 1.6% of EU users) but gives no evidence of effect — [Tech Policy Press](https://www.techpolicy.press/can-the-eu-make-tiktok-take-responsibility-for-its-rabbit-holes/)
- [AUDIT, 2024] Explanations in "Why this video" were often generic or cited actions the account never performed (Mousavi et al., as summarised by [Mosnar et al.](https://arxiv.org/pdf/2504.18140)). Do not use them as ground truth.
- **Misattributions to avoid.** The "Not interested removes 88%" figure is about **YouTube** (Liu et al.), per the [Panoptykon review](https://en.panoptykon.org/sites/default/files/2026-03/-27.02.2026-panoptykon-breaking-the-loop-ke-brief.pdf). Mozilla's "11% effective" is also **YouTube**, 2022 — [Mozilla](https://foundation.mozilla.org/research/library/user-controls/report/). No Mozilla audit of TikTok's button was found.

**Clearing history**
- No official TikTok statement was found that clearing watch or search history changes recommendations. [FOLKLORE] Guides disagree: some call it a reset, others say it only deletes the visible list — [example](https://cloutfluence.com/en/blog/tiktok/how-to-view-your-watch-history-on-tiktok-and-find-your-favorite-videos/). Official text points to "Refresh" as the reset.

### Inferences
- Recommended removal order: keyword/hashtag filters first (they act as a block, not a hint), then "Not interested" on each leak **without watching first**, then instant skipping. Include Spanish and English variants and slang, because genre leaks through unblocked tags.
- Refresh is a sensible start only if the feed is badly polluted and the user will feed it good signals immediately. It also discards good training and briefly shows popular content, the very thing they want to avoid.
- Turning personalisation off works against topic retraining: it yields popular content. It could serve as an anti-addiction mode.

### Gaps
- No controlled audit found of Refresh, Manage topics sliders, Smart Keyword Filters or the AI slider.
- Exact slider list and number of steps are unpublished. Unknown how long a "Not interested" signal lasts.

## Did the 2026 US joint venture change anything for Spain/EU?

### Takeaway
No evidence that it did. The announced retraining uses US user data for US users. As far as public sources show, completion was never announced.

### Cited Findings
- [OFFICIAL, 23 Jan 2026] The TikTok USDS Joint Venture "will retrain, test, and update the content recommendation algorithm on U.S. user data", secured in Oracle's US cloud. Safeguards are framed for US users — [TikTok Newsroom](https://newsroom.tiktok.com/announcement-from-the-new-tiktok-usds-joint-venture-llc?lang=en)
- [PRESS, 30 Jan 2026] A joint-venture spokesperson said retraining had not started — [Campaigns & Elections](https://campaignsandelections.com/industry-news/media-strategists-confront-a-new-era-for-tiktok/)
- [PRESS, 4 Feb 2026] TikTok said no algorithm changes had been made since the new investors took over; researchers said that cannot be verified — [NPR via NHPR](https://www.nhpr.org/2026-02-04/researchers-say-no-evidence-of-tiktok-censorship-but-they-remain-wary)
- [OFFICIAL US SENATE, 29 May 2026] Senator Markey asked TikTok USDS for the expected retraining and deployment timeline (seen via search extract; the PDF blocked direct reading) — [letter](https://www.markey.senate.gov/imo/media/doc/letter_to_tiktok_usds.pdf)
- [FOLKLORE] Creator blogs claiming the new US algorithm is finished cite no TikTok statement.

### Inferences
- Spanish accounts most likely remain on the global/ByteDance-run system. But most audits above used US-located accounts, mostly before the venture, so transfer to Spain is an assumption.

### Gaps
- No TikTok statement explicitly confirming "EU users are unaffected" was found.

## What has the EU found (2024-2026)?

### Takeaway
TikTok was fined €1.91 billion on 17 December 2026 for addictive design. That is a final decision, though TikTok says it will appeal. A separate case on the recommender's "rabbit holes" is still preliminary. The product may change during 2027.

### Cited Findings
- [OFFICIAL, 19 Feb 2024] Formal DSA proceedings opened — [Commission IP/26/2854, background](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2854)
- [OFFICIAL, 6 Feb 2026] Preliminary finding: infinite scroll, autoplay, push notifications and the highly personalised recommender breach the DSA — [Commission](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-tiktoks-addictive-design-breach-digital-services-act). **Now superseded by the December decision.**
- [OFFICIAL, 6 Nov 2026, PRELIMINARY] Rabbit-hole effect. The Commission says TikTok should rely more on explicit preferences, **disable viewing time as a recommendation indicator**, make controls easier to use, and test the algorithm regularly — [IP/26/2361](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2361)
- [OFFICIAL, 17 Dec 2026, FINAL DECISION] €1.91 billion fine. TikTok must disable key addictive features such as infinite scroll, add effective screen-time breaks and prevent night use by minors. Action plan due by end of May 2027. The Commission cites data that users can easily watch more than 500 videos a day. The full decision is not yet published — [IP/26/2854](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2854)
- [PRESS, 17 Dec 2026] TikTok disagrees and will appeal — [TechCrunch](https://techcrunch.com/2026/12/17/tiktok-fined-2b-by-eu-over-harmful-impact-of-its-addictive-design/)
- [COURT, 2024] The 60-minute default prompt cut teen use by only about 1.5 minutes a day (from about 108.5 to 107) — [NPR/OPB](https://opb.org/article/2024/10/11/tiktok-knows-its-app-is-harming-kids-new-internal-documents-show). So the built-in timer is not a real anti-addiction tool.

### Inferences
- If the Commission prevails on viewing time, a tool built only on dwell-time manipulation could lose power, while explicit controls would gain it. Support both.

### Gaps
- No evidence that TikTok had changed the EU product by 30 Dec 2026. The July 2026 minors findings were not examined, as they do not concern an adult viewer.

## What works on tiktok.com versus only in the app?

### Takeaway
Watching, searching and the personalisation on/off switch are supported on the web. Official instructions for filters, sliders and refresh are app-only. A 2025 audit found web likes and follows often missing from TikTok's own records.

### Cited Findings

| Action | tiktok.com | Mobile app |
|---|---|---|
| Watch / skip shapes feed | Yes, shown by audits | Yes |
| Search then watch | Yes, shown by audits | Yes |
| Like / follow as signal | **Doubtful** (2025 audit) | Yes |
| Not interested | Documented through **Report → Other → "I'm not interested in this content"** | Long-press or Share |
| Personalised feeds on/off | Yes: right-click post → Manage feeds | Yes |
| Personalised search on/off | Yes | Yes |
| Keyword filters | App steps only | Yes |
| Manage topics | App steps only | Yes |
| Refresh For You | App steps only | Yes |
| Why this video | App steps only | Yes |

- [OFFICIAL, live 30 Dec 2026] Table sources: [Not interested](https://www.tiktok.com/support/faq_detail?id=7636670088171035157), [personalisation](https://www.tiktok.com/support/faq_detail?id=7543604773367536184), [filters](https://www.tiktok.com/support/faq_detail?id=7543604779394832952), [topics](https://www.tiktok.com/support/faq_detail?id=7636676986101996052), [refresh](https://www.tiktok.com/support/faq_detail?id=7543604772348271109), [For You](https://www.tiktok.com/support/faq_detail?id=7581820706028296760)
- "App steps only" means the help page gives no web route. It does not prove the website lacks one.
- [AUDIT, 2025] In GDPR data exports, watch history matched almost exactly, but likes and follows were missing for most bot accounts **and for non-bot accounts used only through the webpage**; actions made in the app appeared normally. The authors conclude web likes/follows may not reach the recommender — [Mosnar et al.](https://arxiv.org/pdf/2504.18140)
- [AUDIT, 2025-26] Counter-evidence that the web is still usable: a later study using Chrome on tiktok.com (watch + like + bookmark) reached 60-80% on-topic for politics. It cannot say which of the three actions did the work — [Pecher et al.](https://arxiv.org/pdf/2603.20723v1)

**Automation risk**
- [AUDIT, 2025] 5 bots were banned during one web audit and 15 more afterwards, mostly those with only implicit actions; faulty proxies were a suspected cause — [Mosnar et al.](https://arxiv.org/pdf/2504.18140). The later study reported no bans during the study itself, but had bans and login problems while setting up — [Pecher et al.](https://arxiv.org/pdf/2603.20723v1)
- [OFFICIAL, live Dec 2026] EEA terms forbid extracting "any data or content from the Platform using any automated system or software" not provided or approved by TikTok, and "inauthentic behaviours such as operating spam or impersonation accounts". Breach can lead to account termination — [EEA Terms of Service](https://www.tiktok.com/legal/page/eea/terms-of-service/en)
- [OFFICIAL, live Dec 2026] Liking too fast can trigger an alert and a suggested 24-hour wait — [TikTok Help Centre](https://www.tiktok.com/support/faq_detail?id=7636670088171035157)

### Inferences
- Lowest-risk design: one-time guided setup in the phone app (filters, sliders, optional refresh), then a browser helper that suggests searches and flags or skips off-topic videos while the user watches. Do likes and follows in the app.
- Using the web "Report" route in bulk is unwise: it sits inside the reporting flow, and the terms also prohibit "clearly unfounded" reports.
- GDPR data export is a free way to test which web actions on the user's own account are actually recorded.

### Gaps
- Not tested on a logged-in account: whether the web player now has a direct "Not interested" item, whether web settings expose filters, or whether the 2025 missing-likes problem persists.
- Whether filters set in the app also apply on tiktok.com was not found.

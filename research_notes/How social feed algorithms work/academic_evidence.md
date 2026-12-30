# Academic and audit evidence: how viewer behaviour changes recommendations (as of 30 Dec 2026)

Labels: PEER-REVIEWED / PREPRINT / NGO AUDIT / PRESS / THESIS. Numbers were read in the paper text unless marked "(search extract only)". "PREPRINT copy" means the arXiv version was read; a published version may differ. Dates in brackets are data-collection dates where the paper gives them.

**Bottom line for the tool**
1. Topic-consistent watching shifts feeds quickly. On TikTok the shift starts after roughly 66 videos (gaming), 140 (food) or 93 (both) on average, and topic share reaches about 40-70% within 200 or more videos. ~100 videos is enough to start a shift, not to finish one.
2. The closest real-user test of this idea (YouTube, N=2,142, background playback for 2 weeks) worked. It doubled news recommendations, raised actual consumption, and partly persisted one week after stopping.
3. "Not interested" plus not watching suppresses topics strongly in clean accounts. If the human starts watching the topic again, it relapses within 200 videos in many runs. The bot's training is not durable against contrary human behaviour.
4. Client-side filtering or reranking does not depend on the platform "learning", but it has mostly been tested on web feeds, not in native mobile apps.
5. No rigorous controlled audit of topic training, "not interested" or reset was found for **Instagram Reels**. For X, the only controlled topic-by-action test found (mid-2024) showed weak responsiveness.

## Sock-puppet audits: which actions shift recommendations most, how fast, by how much?

### Takeaway
Watching (dwell or rewatching) matching videos while skipping the rest is the most consistently effective signal on short-video feeds. Likes help. Findings on follows conflict. Search works as a TikTok seed but had almost no homepage effect on YouTube. Rankings differ by platform and year, and TikTok findings have already failed to replicate.

### Cited Findings

**TikTok**
- PREPRINT (ICWSM 2026 formatting; thanks ICWSM reviewers; posted May 2026). Kaplan et al., mobile app, cloned accounts. Seeding was a topic search plus watching 25 results. Accounts then scrolled 200 For You videos, watching on-topic ones fully and skipping others after 0.2-2 s. Topic share: cooking 44.5% (baseline 8.5%), sports betting 44.5% (baseline 1.5%), fitness 38% (baseline 1.5%). — [When 'For You' Isn't For You](https://arxiv.org/abs/2605.10690)
- PREPRINT (Jun-Aug 2024). Baumann et al., 42 bots, 14 runs per condition. GPT-3.5 judged relevance; bots rewatched, liked and followed on matches, and watched only 5-10% of other videos. Amplification onset averaged ~65.7 videos for gaming, ~140 for food and ~93.2 for both together, mostly within the first 200. Interest-aligned share: gaming 67.4%, food 52.3%, both together 67.2%. — [Dynamics of Algorithmic Content Amplification on TikTok](https://arxiv.org/abs/2503.20231)
  - Dual-interest bots were dominated by one topic: steady state ~49% gaming vs 18% food (same source). More amplification meant less hashtag exploration.
- PREPRINT (Sep 2025 and Jan 2026). Pecher et al., 68 accounts driven by GPT-4.1, over 80,000 unique videos, 1 seeding day (search) plus 9-15 days of interaction. Videos of interest quickly rose to ~70% overall, and to ~60-80% for US politics accounts. — [Algorithmic Audit of Personalisation Drift](https://arxiv.org/abs/2603.20723)
  - Share did not stay flat: for US politics accounts, late on days 3 and 6, "exploration phases" cut relevant videos to ~20%. Otherwise only 10-20% fell outside interests.
  - When accounts had both a polarising and a neutral interest (cooking), cooking dominated for every polarising topic except US politics. Some topics are harder to train.
- PREPRINT (1-7 Jan 2026). 30 fresh accounts, 8,727 videos, LLM agents. Engaging (watching 25 s longer) held mental-health content at ~45% of the daily feed. Actively skipping it left 11-13%. Watching everything equally for 6-8 s left 16-20%. One initial search left a lasting footprint after day 2 even without engagement. — [Seeking Help, Facing Harm](https://arxiv.org/abs/2604.14832)
- PEER-REVIEWED (WWW 2022; web version). Boeker & Urman ranked follow > watch duration > like, with watch only marginally above like. — [Personalization Factors on TikTok](https://arxiv.org/abs/2201.12271)
- **Contradiction:** Mosnar et al. (listed as SIGIR 2025; PREPRINT copy) re-ran these designs and found watching was a *stronger* signal than following. Watching under 100% had little effect, 200% was about the same as 100%, and 400% (repeat watching) had a strong effect. The like signal looked like exploration first and overtook watch only after ~1,000 videos. Videos with interest hashtags were ~36% of the feed; followed or predefined creators only 6%. — [Revisiting Algorithmic Audits of TikTok](https://arxiv.org/abs/2504.18140)
  - **Important for a web bot:** GDPR exports from their bots matched the watch history but *lacked most likes and follows made on the web interface*. Mobile-app actions did appear. Web likes and follows may not count (same source).
  - Some accounts were flagged or (shadow)banned; the authors call for post-run integrity checks. They describe audit findings as having "short-term validity".
- PREPRINT (Feb 2025). AutoLike uses reinforcement learning to choose actions, and drove TikTok to serve about 2x as much negative mental-health content as a control. This shows that adaptive action selection can steer the feed. — [AutoLike](https://arxiv.org/abs/2502.08933)

**YouTube, X and Reddit in one design**
- PREPRINT (25 May-2 Jun 2024). Habib et al., crossover sock-puppet trial. Effects are changes in topic prevalence on the homepage (first interaction). — [Uncovering the Interaction Equation](https://arxiv.org/abs/2407.07227)

| Platform | Action effects |
|---|---|
| YouTube | View +21.2%, Like +17.5%, Subscribe +4.3%, Search +0.43% (not significant). Likes raised topic prominence (ranking) by 28.6%. |
| X | Follow +2.6% prevalence and +5.7% prominence. Like +7.44% prominence only. The authors say X is "rarely responsive to user actions". |
| Reddit | Joining a community +21.7%, opening a post +4.22%, upvoting +3.26% |

  - Exploratory-content score: YouTube 0.29, Reddit 0.53, X 0.65 (higher = less driven by past behaviour).
  - Repeated doses on YouTube added up almost linearly; likes had the steepest slope.
  - On X, repeated engagement with *political* content eventually had a negative effect compared with control.
- PREPRINT (5-28 Nov 2024). LLM-driven agents on X: 1,120 accounts, 14 personas, actions like / follow / read replies / ignore. Compared with the Following feed, For You amplified toxic (+39.2%), polarizing (+32.3%) and political (+14.2%) content. It measured amplification, not training speed. — [Using AI Agents to Automate Black-Box Audits](https://arxiv.org/abs/2606.30801)

**YouTube Shorts**
- THESIS (TU Delft master's; few runs, up to ~1,000 videos). An LLM bot found watch most influential (relevant videos ~70% of the last 100), like second (~50%), vs ~20-25% for an all-skipper. Likes had an effect only when given to 75% or more of relevant videos. Share and dislike had minimal influence. **Consistency mattered.** — [Auditing YouTube Shorts](https://repository.tudelft.nl/file/File_2759f54b-4982-42c4-b6f0-7fdd8094aa63?preview=1)

**Instagram**
- PEER-REVIEWED (*Telematics and Informatics* 103, 2025). Hilbert et al. audited YouTube, Instagram and TikTok; recommendations adapted after one session. Accounts behaving like 8-year-olds got almost 7x more child-directed content than those behaving like 16-year-olds. "Struggling teen" accounts got over 30% more problematic content. Read on the author's page only; no per-action or per-platform breakdown seen. — [#BigTech @Minors](https://www.martinhilbert.net/bigtech-minors-social-media-algorithms-have-actionable-knowledge-about-child-users-and-at-risk-teens/)
- PRESS (WSJ with Northeastern's Laura Edelson, 2024; search extract only, page returned 404). New teen accounts that watched racy Reels and skipped others got more explicit recommendations within minutes, without following or searching. Meta called it "an artificial experiment". — [Yahoo/WSJ](https://sg.finance.yahoo.com/news/instagram-recommends-sexual-videos-accounts-093000954.html)

**Other platforms**
- PREPRINT (Jan 2026). PersonaAct trained multimodal agents and tested escape by reversing the persona. "Bubble Escape Potential" (higher = easier) was 0.27-0.34 on Bilibili, 0.24-0.27 on Kuaishou, and 0.11-0.29 on Douyin. Escape was incomplete: some old categories persisted. Only two personas. — [PersonaAct](https://arxiv.org/abs/2601.22547)

### Inferences
- Best-supported recipe: search to seed (TikTok), fully watch or rewatch matches, skip non-matches within 2 s, and like most matches. Treat follows as useful but uncertain.
- A 100-video session is near the average TikTok onset point (~66) but below the 200 used in most tests. Plan for 200+ videos across several days and expect exploration dips.
- Too many target topics may leave weaker ones under-served.
- For X, choosing follows and lists probably matters more than liking. This rests on one 2024 study.
- Prefer native-app actions over web on TikTok if likes and follows are meant to count.

### Gaps
- No isolated test of *sharing*, *saving* or *commenting* on TikTok or Instagram was found; the Shorts share result is thesis-level.
- No controlled per-action audit of Instagram Reels was found.
- No study was found of X's topic responsiveness after 2024. X's ranking system may have changed since.
- Percentages are not comparable across studies: topic labels, baselines and metrics all differ.

## Data donation: how much is explained by behaviour, and how do real users differ from bots?

### Takeaway
About 30-50% of early TikTok recommendations can be attributed to a user's observable history. The rest is exploration or unexplained. Real users have broad, rotating interests, so one session moves an established account less visibly than a fresh bot account.

### Cited Findings
- PEER-REVIEWED (WWW 2024). Vombatkere et al.: 347 donors and 9.2M views in total, with 220 users' first 1,000 videos analysed. ~50% of videos were labelled "exploit" for real users, vs 31% for randomly behaving bots and 20% for a randomised baseline. The authors conclude 30-50% exploit user interests. — [TikTok and the Art of Personalization](https://arxiv.org/abs/2403.12410)
  - More- vs less-personalised users: fraction liked 0.14 vs 0.03 (high impact), fraction from followed accounts 0.3 vs 0.02 (high), watch percentage 93% vs 84% (medium), early skip rate 0.11 vs 0.09 (**low**, p=0.14). Correlational.
- PEER-REVIEWED (CHI 2024; donations covering Jul 2020-Feb 2022). Zannettou et al.: median 89.9 videos per day; average views rose from ~107/day to over 200/day after 80 days. Only 10.3% of views came from followed accounts. Most participants finish only 30-50% of videos. — [Analyzing User Engagement with TikTok](https://arxiv.org/abs/2301.04945)
- PEER-REVIEWED (CHI 2026). Masood et al., donated histories plus user studies. — [Counting How the Seconds Count](https://arxiv.org/abs/2503.20030)
  - ~50% of a day's watch time falls in the user's top 5 topic clusters, out of ~52.5 clusters recommended daily.
  - About 4 of the top 5 clusters change between consecutive days. Over six months only 22% of time goes to the overall top 5. Exploitation is heavy within a day but rotates.
  - After a like or share, there was **little change in the immediately following recommendations**, contrary to folk belief.
  - Randomly dropping videos from the recommended sequence degraded user experience, so naive filtering has a cost.
- PEER-REVIEWED (PNAS 2023). YouTube audit with 100,000 sock puppets. — [Haroon et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10723127/)
- PREPRINT copy (watch histories Oct 2021-Dec 2022). "Counterfactual bots" replayed real users' YouTube histories. Following recommendations blindly led to *less* partisan content than the real user's own choices. The authors attribute partisan consumption mainly to user preference. — [Hosseinmardi et al.](https://arxiv.org/abs/2308.10398)

### Inferences
- The lack of an immediate post-like effect does not contradict the audits. A single action is weak; a consistent pattern over tens to hundreds of videos is strong.
- At a median ~90 videos per day, a 100-video bot session is only about one day of ordinary use. The human's behaviour quickly outweighs an occasional session.
- Expect noise: measure topic share over 100+ videos across several days, not over the next few posts.

### Gaps
- "Exploit" is inferred from shared hashtags and creators, not platform ground truth. Unexplained does not mean random.
- No comparable data-donation decomposition was found for Instagram or X.
- No study was found of retraining *mature real accounts* on TikTok or Instagram with a bot.

## Removing topics: do "not interested", dislike, block, skipping, history deletion and reset work?

### Takeaway
They work in single-topic test accounts (reductions up to 84-88%) but much less for real users (11-43% in Mozilla's experiment). Deleting the causal watch history and pressing "not interested" beat dislike. Independent evidence on feed-reset buttons is missing.

### Cited Findings
- PREPRINT (ICWSM 2026), TikTok, 200 videos after training (Kaplan et al.). Cooking share: kept watching 30.5%, skipped 16% (-47.5%), "Not interested" 4.75% (-84.4%, not significantly different from baseline). — [Kaplan et al.](https://arxiv.org/abs/2605.10690)
  - Over 15 runs, "Not interested" usually beat skipping. The two did not differ in 2/5 cooking, 2/5 fitness and 1/5 sports-betting runs.
  - The test sent persistent negative signals on every topic video, and offered **no replacement topic**, so substitution was not tested.
- PREPRINT copy (Aug 2022), YouTube, 139 sock puppets, 4 topics, 40 repetitions. — [How to Train Your YouTube Recommender](https://arxiv.org/abs/2307.14551)

| Strategy | Average relative change in topic share on homepage |
|---|---|
| "Not interested" | -88% (significant in all 4 topics) |
| Delete from watch history | -77% (3 of 4 topics) |
| "Don't recommend channel" | -49% |
| Dislike the watched video | -45% |
| Watch neutral videos only | -38% (2 of 4 topics) |
| Do nothing | +32% (not significant) |

  - **None** of them significantly reduced topic videos on the video-page sidebar.
  - 44% of surveyed users did not know "Not interested" existed.
- **Contradiction.** NGO AUDIT (Mozilla, Dec 2021-Jun 2022; randomised groups among 22,722 volunteers; 567,880,195 recommendations). Bad recommendations prevented vs control: "Don't recommend channel" 43%, remove from history 29%, dislike 12%, "Not interested" 11%. — [report PDF](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf); [per-button figures](https://www.mozillafoundation.org/en/youtube/user-controls/)
  - Baseline bad-recommendation rate was only ~2.3%. The unit was similarity to one rejected video, not a topic's share of the feed.
  - YouTube disputed the study, saying its controls are not meant to filter whole topics. PRESS (search extract only) — [TechCrunch](https://techcrunch.com/?p=2402640)
- PEER-REVIEWED (RecSys 2021 Best Paper; Mar 2021; journal extension ACM TORS). Tomlein/Srba et al., YouTube: watched 40 misinformation-promoting videos, then 40 debunking ones. Bubbles could be burst by watching the opposite content, but **results varied by topic**. A bubble did not always form in the first place. — [Tomlein et al.](https://arxiv.org/abs/2203.13769); [Srba et al.](https://arxiv.org/abs/2210.10085)
  - They ran a short check that YouTube's delete-all-history button really resets personalisation, and then used it between runs (Srba et al.).
- PEER-REVIEWED (CHI 2025), 14 TikTok users. "Algorithmic persistence": little or no success removing unwanted content. Fast scrolling was the most common tactic (9/14); only 2/14 used "Not interested". Accidental rewatches and a single search were blamed for unwanted topics. — [Vera & Ghosh](https://arxiv.org/abs/2504.13895)
- THESIS: dislike had minimal effect on YouTube Shorts. — [TU Delft](https://repository.tudelft.nl/file/File_2759f54b-4982-42c4-b6f0-7fdd8094aa63?preview=1)

### Inferences
- The gap between Liu et al. (-88%) and Mozilla (11%) probably comes from repetition (40 presses on one topic vs occasional use), clean vs lived-in accounts, and different metrics. For a tool, **repeat the signal on every matching item**, rather than pressing once.
- Best-supported removal bundle: explicit "not interested" each time, delete offending watch history (YouTube), block recurring channels, never dwell, and train a replacement topic in parallel. The replacement step is an inference, not a tested result.
- Do not have a bot open or watch junk videos in order to dislike them: the view itself is a signal.

### Gaps
- **No independent measurement was found of TikTok "Refresh", Instagram "Reset suggested content" or Instagram "Your Algorithm"**: neither initial effect nor time to drift back.
- No controlled audit was found of "not interested" on Instagram or X, or of keyword filters.
- Nothing found follows topic suppression for months.

## Dynamics: decay, persistence and relapse if the human resumes old habits

### Takeaway
Recommenders forget at different speeds by surface: about 30 videos for the YouTube sidebar, over 90 for its homepage. Prior history lengthens the tail. Old topics often return within 200 videos once the user watches them again. Yes: continued human dwelling on junk can undo the training.

### Cited Findings
- **Relapse test**, PREPRINT (ICWSM 2026), TikTok. After 200 videos of negative signals, accounts resumed watching the topic for 200 videos. Relapse = significantly more topic videos than an account that kept rejecting. — [Kaplan et al.](https://arxiv.org/abs/2605.10690)

| Topic | Relapse after skipping only | Relapse after "Not interested" |
|---|---|---|
| Cooking | 5/5 | 2/5 |
| Fitness | 4/5 | 2/5 |
| Sports betting | 2/5 | 1/5 |

  - Total: 11/15 vs 5/15. Explicit rejection is more robust, but not permanent. (Totals calculated here.)
- **Forgetting time**, PREPRINT copy, YouTube. After switching from far-right to moderate videos, the topic left the sidebar in ~30 videos whatever the history. On the homepage the average became neutral after ~30, but a small non-zero share **remained at the end of 90 videos**. A 120-video history took longer to fade from the homepage than a 30-video one. — [Hosseinmardi et al.](https://arxiv.org/abs/2308.10398)
- **Best evidence for the proposed tool: PEER-REVIEWED (PNAS Nexus, Nov 2024).** Yu, Haroon et al.: 2,142 frequent YouTube users, 4 weeks. A browser extension silently played news videos in the background every 10 minutes while the browser was open, in weeks 2-3. — [Nudging recommendation algorithms](https://escholarship.org/uc/item/76s0z240) (DOI 10.1093/pnasnexus/pgae518)
  - News recommendations: 7.90% at baseline, 16.42% during treatment, **19.02% in the week after it stopped**. Control stayed at ~7.7% during treatment.
  - News actually watched: 4.50% at baseline, 18.67% during, 8.71% after.
  - Regression: +1.01 news videos per active day during treatment (P<0.001), falling to +0.25 the week after (P=0.008).
  - Simply **reminding** users to watch news had no significant effect. Total engagement did not fall. No effect on the attitudes measured (per the [SSRC summary](https://mediawell.ssrc.org/?p=510059), search extract only).
  - Dose, from 8,600 sock puppets: injected videos equal to 10% of history raised news recommendations 1.86x, 50% 3.64x, 80% 5.30x. Fixed counts: 1 video 1.27x, 9 videos 2.08x, 20 videos 2.90x. Histories were short (median 51 videos). Randomly chosen videos (1.91x) beat popular ones (1.61x).
  - Design lesson from the authors: because real users keep adding their own views, injections must be repeated and interleaved with them. They injected one video at a time, at intervals, in a tab the user could not see. In bots, the 10-minute schedule gave up to 1.49x news recommendations.
  - Caveats: the viewing figures during treatment may include injected plays (not verified here); week-4 attrition was higher; only one week of follow-up; it *added* a topic and did not remove junk.
- THESIS (UC Davis 2025; also [2022 preprint](https://arxiv.org/abs/2203.10666)). A reinforcement-learning agent chose YouTube videos to rebalance homepages: 1,894 sock puppets, each with 100 prior videos. Injecting 100 videos cut very-left content from 51.23% to 37.34%, but very-right only from 44.73% to 42.40%. **Matching the whole history one-for-one produced only partial change, and some interests barely moved.** — [Haroon dissertation](https://escholarship.org/uc/item/63f8z0wh)
- PREPRINT (Jun 2026). Large field experiment on an unnamed short-video platform (10% of users treated). A one-week campaign changed about 1 in 400 recommendations but led to a lasting policy update. Late-night use rose 14.75% that week and was still 3.6% higher in week 8. Overall use was +2.18%, then ~0.8-1.0% through week 6. — [Luo, Yao & Zhang](https://arxiv.org/abs/2606.08265)
  - Two lessons: small doses that reveal *genuine latent interest* can persist for weeks, and an intervention intended to reduce use **increased** it.
- PEER-REVIEWED (Nature, Feb 2026; experiment in 2023, ~7 weeks, 4,965 X users). Turning the algorithmic feed on led people to follow more conservative activist accounts (+0.18 s.d. among a scraped subsample). They kept those follows after switching it off. — [Political effects of X's feed algorithm](https://www.nature.com/articles/s41586-026-10098-2)
- NGO AUDIT. Mozilla suggests YouTube's interest model may decay over time, but offers this only as a possible explanation. In its survey, 23.7% of coded "mixed" responses said unwanted videos crept back. — [Mozilla](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf)
- PREPRINT. TikTok re-explored periodically despite consistent behaviour (dips to ~20% relevant for US politics accounts). — [Pecher et al.](https://arxiv.org/abs/2603.20723)

### Inferences
- **Direct answer: yes, the training can be undone.** Bot and human feed one profile. What matters is the ratio and recency of signals. If the human watches 90 junk videos a day, one weekly 100-video session is unlikely to hold.
- Design implications: small frequent doses instead of one big reset; make the bot's share at least comparable to the human's viewing; keep explicit negatives running; intercept junk for the human too (block, filter or cap time); monitor topic share and re-dose when it drops.
- On X, follows are durable state. Cleaning the follow list is likely to outlast engagement training.
- The best case is content the user truly enjoys. The YouTube trial and the short-video field experiment both persisted partly because users responded to the new content. If they do not engage with it, expect decay.
- A better-matched feed may *increase* total time spent. Track time as well as topic share.

### Gaps
- **No published half-life in days was found** for TikTok, Instagram or X. Available figures are counts of videos.
- No experiment was found with a bot training a topic while a human simultaneously consumed junk on the same account. This is the user's exact scenario. A personal A/B log would be new evidence.
- No drift-back measurement after an official reset was found.

## Engagement vs stated preferences, strategic users and folk theories

### Takeaway
Feeds optimise for what people react to, which can differ from what they say they want. Users already try to train algorithms on purpose, and the theory supports giving the deliberate self its own signal.

### Cited Findings
- PEER-REVIEWED (PNAS Nexus 2025; Feb 2023 data, 806 Twitter users). The engagement ranking amplified anger (+0.47 SD) and out-group animosity (+0.24 SD). Users rated its *political* tweets worse than chronological ones (-0.18 SD), but its tweets **overall slightly better** (+0.06 SD). — [Milli et al.](https://arxiv.org/abs/2305.16941); [journal version](https://academic.oup.com/pnasnexus/article/4/3/pgaf062/8052060)
  - Re-ranking by stated preference reduced angry and hostile content, but may reinforce content people already agree with.
- THEORY (PREPRINT copy). Kleinberg, Mullainathan & Raghavan model an impulsive "system 1" that takes the next item and a deliberate "system 2" with the person's actual preferences. More engagement can mean higher *or* lower welfare. — [Inconsistent Preferences](https://arxiv.org/abs/2202.11776)
- WORKING PAPER (NBER 2023; search extract only). Agan et al. found out-group bias in Facebook's News Feed, which relies on fairly automatic behaviour, but not in People You May Know, which relies on deliberate choices. — [Automating Automaticity](https://www.nber.org/papers/w30981)
- PREPRINT/industry workshop (2024). Across platforms: engagement ranking raises retention; adding quality signals and "do you want to see this" surveys raises it further. User controls are **rarely used**, but when used correlate well with quality and survey answers. — [Cunningham et al.](https://arxiv.org/abs/2402.06831)
- PREPRINT (Dec 2026 version). Cen, Ilyas et al., lab music player, 750 recruited and 657 analysed. People told they would get personalised recommendations used some controls ~40% more. Those told likes matter used like/dislike 80% more than those told dwell matters. 47% reported strategising in real life, e.g. avoiding clicks or keeping separate accounts per mood. — [Measuring Strategization](https://arxiv.org/abs/2405.05596)
- Folk theories can be wrong. PEER-REVIEWED: the belief that one like instantly changes the next videos was not supported on TikTok. — [Masood et al., CHI 2026](https://arxiv.org/abs/2503.20030)
- NGO AUDIT. Mozilla participants described avoiding "guilty pleasure" videos, using private browsing (43 mentions) and separate accounts (73 mentions) to protect recommendations. — [Mozilla](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf)

### Inferences
- The tool is effectively a system 2 proxy: it produces the signals the user would give on reflection.
- Separate profiles (a "junk" account or logged-out viewing) are a cheap way to stop system 1 signals contaminating the trained account. Users do this; no study measuring it was found.

### Gaps
- No field experiment was found that trained a commercial feed only on deliberate choices and measured well-being.

## Alternatives: reranking and filtering outside the platform

### Takeaway
Browser extensions with LLM classifiers can change what people see immediately and at scale. Outcome effects are real but small. No head-to-head with algorithm training exists; the two approaches complement each other.

### Cited Findings
- PEER-REVIEWED (Science, Nov 2025; PREPRINT copy read; 2024 US election). Piccardi et al.: 1,256 X users, 10 days (3 baseline, 7 treatment). An extension reranked the web feed with an LLM, with negligible added load time. — [Reranking partisan animosity](https://arxiv.org/abs/2411.14652)
  - Downranking hostile content: +2.11 points out-party warmth (0-100). In-feed anger -5.05 and sadness -3.68 points. Emotion effects did **not** persist to the post-survey.
  - Cost: 170 fewer posts viewed and 24 fewer likes, though like *rate* rose 0.61 points.
- PREPRINT (v2 Aug 2026). Prosocial Ranking Challenge: 9,386 desktop users (search extract) on Facebook, X and Reddit, five rerankers, six months, 196M feed items. Polarization -0.027 SD pooled; best arms -0.042 and -0.044. Time: Facebook -0.37 min/day, Reddit -0.2, X +0.32. — [PRC](https://arxiv.org/abs/2603.19626)
- PEER-REVIEWED (WWW 2025). DiscomfortFilter: user-written natural-language rules, LLM extension on Zhihu, 24 users, 1 week. Precision 72.1%, recall 84.4%. Users reported over-filtering. — [DiscomfortFilter](https://arxiv.org/abs/2410.05411)
- PREPRINT. Bonsai: natural-language feeds on Bluesky, 15 users, multi-week. Helped separate intent from engagement, but took more effort than people are used to. — [Bonsai](https://arxiv.org/abs/2509.10776)
- PEER-REVIEWED (CHI 2026). An LLM *interview* that elicits feed preferences, N=400. Users preferred the resulting feed over their own written description 48% vs 29% (23% neutral). — [Feed Elicitation](https://arxiv.org/abs/2602.18594)

### Comparison (inference from the evidence above)

| | Train the platform's algorithm | Filter or rerank client-side |
|---|---|---|
| Speed | Tens to hundreds of videos | Immediate |
| Works in native mobile apps | Yes, carries across devices | Not shown; studies used desktop/web |
| Durability | Decays or relapses with contrary use | Lasts while installed |
| Removes junk reliably | Partly; exploration continues | Yes, within classifier error (~72% precision / 84% recall in one study) |
| Brings in new good content | Yes | Only if it can add inventory |
| Main risk | Account flags; contrary human signals | Breakage; false positives |

### Inferences
- The strongest design is a hybrid: use an LLM interview to define topics, train the feed with frequent small doses, and hide junk client-side. Hiding also stops the human from dwelling, which protects the training.
- LLM topic classification is good enough: GPT-3.5 reached F1 0.87-0.95 on metadata in [Kaplan et al.](https://arxiv.org/abs/2605.10690), and GPT-4.1 95-98% accuracy with audio transcripts in [Pecher et al.](https://arxiv.org/abs/2603.20723). "Low-value/addictive" is fuzzier than a topic and was not validated in these studies.

### Gaps
- No study compares training with filtering on the same users.
- No filtering or reranking field study was found for TikTok, Reels or Shorts.
- No study was found measuring reduced compulsive use as a result of either approach.

## Overall evidence quality and contradictions

### Takeaway
The direction is well supported (consistent behaviour moves feeds), but exact numbers are perishable and mostly from young, single-interest bot accounts.

### Cited Findings
- Watch vs follow on TikTok: [2022](https://arxiv.org/abs/2201.12271) says follow, [2025](https://arxiv.org/abs/2504.18140) says watch, and [donation data](https://arxiv.org/abs/2403.12410) says likes and follows correlate most.
- Skipping: strong in bots ([-47.5%](https://arxiv.org/abs/2605.10690)), low-impact in [real-user data](https://arxiv.org/abs/2403.12410).
- "Not interested" on YouTube: [-88%](https://arxiv.org/abs/2307.14551) vs [11% prevented](https://www.mozillafoundation.org/en/youtube/user-controls/).
- Search: a lasting effect on [TikTok](https://arxiv.org/abs/2604.14832), none significant on the [YouTube homepage](https://arxiv.org/abs/2407.07227).
- Audits can violate platform terms and trigger flags or bans; the authors rely on a legal research exemption under the EU DSA. — [Mosnar et al.](https://arxiv.org/abs/2504.18140)

### Inferences
- Confidence: HIGH that consistent watching shifts TikTok and YouTube; HIGH that relapse happens; MEDIUM that explicit rejection beats skipping; LOW for Instagram specifics; LOW-MEDIUM for X.
- The DSA research exemption those authors cite would not obviously cover a personal automation tool. Check terms per platform.

### Gaps
- Not retrieved in full: Hilbert et al. (paywalled), the WSJ article, and the Science and PNAS journal versions (preprints used).

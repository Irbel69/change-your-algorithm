# Instagram recommendation systems from the viewer's side (as of 30 December 2026)

Label key: **OFFICIAL** = Meta/Instagram page or executive statement. **META RESEARCH** = paper/engineering post written by Meta staff (first-party, often a preprint, not independently checked). **PEER-REVIEWED OR AUDIT** = independent academic/NGO/court evidence (preprints marked). **PRESS**. **FOLKLORE** = marketing/SEO blog without a primary source.

Access notes: Transparency Center cards and Help Center pages were read directly (Help Center in its Spain/Spanish locale, December 2026). Help Center pages carry no visible update date, so they are dated "read Dec 2026". No logged-in account was used: nothing here confirms what a particular Spanish account shows.

## Which viewer signals does each surface use, and what is known about their relative importance?

### Takeaway
Instagram runs separate systems per surface; all of them mix passive signals (seconds watched, <3 s skips, completion, profile visits) with explicit ones (likes, saves, reshares, comments, follows, Not interested). Meta publishes signal lists but no weights. The only official ordering is Mosseri's January 2025 "watch time, likes and sends".

### Cited Findings

**Overall ordering**
- OFFICIAL via PRESS (22 Jan 2025): Mosseri: "The top three signals that matter most for ranking are watch time, likes and sends"; "Likes are slightly more important for connected content, and sends are slightly more important for unconnected content." He was addressing creators, about posts' aggregate performance. Comments, saves and follows were not named. — [Social Media Today](https://www.socialmediatoday.com/news/instagram-shares-algorithm-insights-2025/738034/)
- OFFICIAL (Aug 2023, older architecture): Explore's second-stage value formula is "Expected Value = W_click * P(click) + W_like * P(like) – W_see_less * P(see less) + etc." So predicted "see less" is *subtracted*. The weights are not disclosed. Items the user liked, saved or shared are used to find similar items. — [Engineering at Meta](https://engineering.fb.com/2023/08/09/ml-applications/scaling-instagram-explore-recommendations-system/)
- OFFICIAL (cards dated 2025–2026): signals and models "are dynamic and they change frequently"; the cards list "some of the significant predictions", not all of them, and give no weights. — [IG Feed Recommendations card](https://transparency.meta.com/features/explaining-ranking/ig-feed-recommendations/)

**Reels ("Reels Chaining" card, updated 11 Nov 2025) — OFFICIAL**
- Pipeline: gather inventory (followed accounts, plus reels similar to those recently engaged with) → lightweight model picks ~100 → scored and ordered. — [Reels card](https://transparency.meta.com/features/explaining-ranking/ig-reels-chaining/)
- Predictions include: watching less than 3 seconds; watching more than 95% of viewers of same-length reels; tapping "Interested" on the in-stream prompt; commenting; resharing; sharing off Instagram; following the author. — [Reels card](https://transparency.meta.com/features/explaining-ranking/ig-reels-chaining/)
- Viewer inputs named: authors of reels you spent <3 s on; videos you saved; authors' profiles you clicked; time spent watching reels; media/authors you commented on (including "in the past hour"); authors you follow; and, "where data privacy laws permit", posts you reshared and their authors. — [Reels card](https://transparency.meta.com/features/explaining-ranking/ig-reels-chaining/)

**Explore (card updated 22 Jun 2026) — OFFICIAL**
- Retrieval (collaborative filtering, personalized PageRank, two-tower) fetches up to 1,500 items from authors you engaged with and media similar to what you engaged with → two-tower early ranking keeps 100 → multi-task neural network. — [Explore card](https://transparency.meta.com/features/explaining-ranking/ig-explore/)
- States directly: "Click on 'Like' to signal your interest in a post. The recommender system will recommend media similar to the ones you've liked." — [Explore card](https://transparency.meta.com/features/explaining-ranking/ig-explore/)
- Predictions include: >5 s viewing; >95% of a video; reel >11 s or non-reel >6 s; like; save; reshare; comment; follow; clicking "Not Interested"; <3 s watch. Inputs include time on an author's posts, time on the author's profile, profiles clicked, posts saved recently, posts and authors marked Not Interested recently, and how often you swiped to the next reel. — [Explore card](https://transparency.meta.com/features/explaining-ranking/ig-explore/)

**Home feed, recommended posts (card updated 14 Dec 2026) — OFFICIAL**
- Viewer inputs: time spent on an author over the past 84 days; reels viewed in the last 12 hours; entries into feed reels in 7 days; videos with sound on in 7 days; loops of other videos; sound turned on; time on other videos; swiping past a reel "without engaging with it"; previously reshared media; surfaces visited before the current post; device platform. — [IG Feed Recommendations card](https://transparency.meta.com/features/explaining-ranking/ig-feed-recommendations/)
- One input to the follow prediction is "purely generated by LLM to assess the post's content quality". — [IG Feed Recommendations card](https://transparency.meta.com/features/explaining-ranking/ig-feed-recommendations/)
- Save "can help the system show you similar content in the future"; Hide "helps to limit similar content". — [IG Feed Recommendations card](https://transparency.meta.com/features/explaining-ranking/ig-feed-recommendations/)

**Home feed, followed accounts (card updated 14 Dec 2026) — OFFICIAL**
- ~500 posts scored. Inputs: positive actions (like, comment, reshare), time on post, carousel swipes, time on author's profile, share-sheet sends, reshare-button taps in the last 28 days, "which Reels-watch-time group you fall into", behaviour on the first post (seen ≥3 s, ≥10 s, any action). Share prediction considers "whether the post is informative content (news, product reviews, tutorials, how-tos)". — [IG Feed card](https://transparency.meta.com/features/explaining-ranking/ig-feed/)

**Stories (card updated 18 Sep 2025) — OFFICIAL**
- Orders followed accounts only. Inputs: how often you view the author's stories and posts, average viewing time, story likes, replies and messages exchanged ("where data privacy laws permit"), profile visits, exits via "X", Facebook friendship. Low relevance for topic discovery. — [Stories card](https://transparency.meta.com/features/explaining-ranking/ig-stories/)

**Search (card updated 1 Dec 2026) — OFFICIAL**
- Search *results* are ranked by text match, profile visits, social graph, location, popularity of results, and "other posts you've recently viewed or engaged with". A non-personalized results option exists. — [Search card](https://transparency.meta.com/features/explaining-ranking/ig-search/)

**Summary lists in the Help Center (read Dec 2026) — OFFICIAL**
- Suggested posts are based on: accounts followed; posts liked, saved or commented on; connection history; post and account popularity; whether you use web, Android or iOS; and your Threads activity. Watch time is absent from this simplified list although the cards list it. — [Help: how Instagram chooses suggestions](https://help.instagram.com/381638392275939)

**Long-term memory and "true interest" — META RESEARCH**
- DV365 (2025) encodes user histories averaging ~40,000 events, up to 70,000: ~30,000 implicit (impressions/dwell) and ~10,000 explicit on average. Its example split is watch >15 s = positive, <3 s = negative. It targets stable interests, with emerging interests left to online-trained models; deployed in 15 models across Instagram and Threads (Reels, Feed, Explore, Stories, Notifications). — [arXiv 2506.00450](https://arxiv.org/html/2506.00450v1)
- Facebook Reels only (14 Jan 2026): Meta calls watch time and likes noisy; earlier interest heuristics had 48.3% precision against survey answers, and a survey-trained model reached 63.2% and now feeds ranking. The post does not say Instagram uses it. — [Engineering at Meta](https://engineering.fb.com/2026/01/14/ml-applications/adapting-the-facebook-reels-recsys-ai-model-based-on-user-feedback/)

**Folklore to reject**
- Numeric multipliers such as "a send is worth 5x a like" have no primary source; Buffer's guide also says Instagram discloses no exact weights. — [Buffer](https://buffer.com/resources//instagram-algorithms/) (read via search summary only)

### Inferences
- For Reels the ~3 s mark is the most repeatedly documented threshold: leaving before 3 s is a modelled negative; staying past ~11–15 s and finishing are modelled positives.
- Sends/reshares are qualified "where data privacy laws permit", so in the EU part of the sharing/messaging signal may be unavailable. Do not make sends the core of the tool.
- Saves and likes are the cleanest explicit positives: both have an official statement that they bring similar content.
- With tens of thousands of historic events retained, old habits probably keep some influence until diluted.

### Gaps
- No weights, no official per-user ranking of actions, and no public confirmation that Instagram uses the survey-based model.
- Mosseri's statement is nearly two years old; no newer official ordering was found.

## Do passive views and searches count, or only explicit interactions?

### Takeaway
Passive viewing definitely counts and can create false interests. Whether typing a search by itself changes recommendations is not documented in anything found; the content you open and watch afterwards is ordinary behaviour.

### Cited Findings
- OFFICIAL: dwell, <3 s skips, loops, sound-on, profile visits and scrolling past are all listed inputs. — [Feed Recommendations card, 14 Dec 2026](https://transparency.meta.com/features/explaining-ranking/ig-feed-recommendations/); [Explore card, 22 Jun 2026](https://transparency.meta.com/features/explaining-ranking/ig-explore/)
- META RESEARCH (14 Nov 2026 preprint): users rated ~88.5% of the interests Instagram displayed to them as accurate (7,261 ratings, 393 users). Of the *rejected* ones, 41% reflected content "viewed without personal interest" and 29% were transient interests. — [CLEAR, arXiv 2611.19110](https://arxiv.org/abs/2611.19110)
- META RESEARCH: an inferred interest is displayed after support from at least three of the user's own events (the selected threshold). — [CLEAR](https://arxiv.org/abs/2611.19110)
- AUDIT (preprint, Dec 2026; Swiss workshops, 30 participants): children commented "I don't like that, show me less"; the authors argue this likely *increased* exposure because Meta documents commenting as a ranking signal. This is their argument, not a measured effect. — [arXiv 2612.30589](https://arxiv.org/html/2612.30589v1)

### Inferences
- Hate-watching and angry comments are likely counterproductive. Leave quickly, then use Not interested.
- The tool must not linger on unwanted reels (e.g. while classifying them). Pause or skip fast, or the observation itself becomes a signal.
- Searching a topic and then watching, liking or saving results is reasonable, but the documented effect comes from the engagement.

### Gaps
- No official statement found on search queries as an input to Reels/Explore/Feed. Blogs claiming searches are a strong signal: treat as FOLKLORE.

## What user controls exist now, and what do they do?

### Takeaway
"Your Algorithm" is the most direct lever: one topic list across Feed, Reels and Explore since 10 June 2026, but officially "globally in English". Politics is recommendable again, with a See less / Standard / See more setting; this user should pick "Ver más". Most other controls are app-only.

### Cited Findings

**Your Algorithm**
- OFFICIAL timeline: launched 10 Dec 2025 for Reels in the US; extended to Explore 15 Apr 2026 ("available globally in English"); extended to Feed 10 Jun 2026, "now available across Feed, Reels, and Explore Globally in English". — [Instagram announcement](https://about.instagram.com/blog/announcements/reels-algorithm-control?locale=en_US)
- OFFICIAL use: tap the two-lines-with-hearts icon (top right in Reels or Explore), or Settings and activity > Content preferences > Your Algorithm. See the AI summary of topics; type topics to see more or less of; add new ones. Changes apply everywhere. In Explore, interests can also be added/removed from topic pills. Recommended posts carry labels such as "From Running", which can be tapped to update preferences. — [Instagram announcement](https://about.instagram.com/blog/announcements/reels-algorithm-control?locale=en_US)
- PRESS (10 Jun 2026): only interest topics work; asking for "posts from people I follow" returned "no results found". Mosseri said support for people, moods and content types is being worked on. — [Engadget](https://www.engadget.com/2191695/you-can-personalize-your-instagram-algorithm-now/)
- META RESEARCH: typed topics go through the same sensitivity/integrity filters as inferred ones, and a rejected topic shows an error. An accepted addition or removal is stored separately and persists until the user changes it; later inference cannot overwrite it. Free text is accepted. — [CLEAR](https://arxiv.org/abs/2611.19110)
- Spain: "globally" implies Spain is included, but the only language Instagram names is English. A Metricool Spanish guide says availability may vary by region and account. — [Metricool ES](https://metricool.com/es/controlar-algoritmo-instagram/)
- Error to avoid: a search summary claimed the feature supports "English and Spanish" citing Metricool. On the page, that sentence describes AI voice translation, not Your Algorithm. — [Metricool](https://metricool.com/instagram-news/)

**Political content (key for this user)**
- OFFICIAL (Transparency Center, 18 Sep 2025): Meta treats political content "more like other types of content" and may recommend it from unfollowed accounts in Reels, Explore and in-feed recommendations. — [Approach to political content](https://transparency.meta.com/features/approach-to-political-content/)
- OFFICIAL (Help Center, Spain locale, read Dec 2026): Profile > Menu > Content preferences > Political content, with **Ver menos / Estándar / Ver más**. "Ver más" shows more suggested political or social-topic content. It covers governments, elections and social topics, and does not judge viewpoint. — [Political content control](https://help.instagram.com/339680465107440)
- PRESS (8 Jan 2025): Mosseri announced the reversal; Standard is the default; rollout US first, then the rest of the world in the following weeks. — [Engadget](https://www.engadget.com/social-media/threads-and-instagram-will-recommend-political-content-after-all-232343107.html)
- **OUTDATED:** 2024 articles saying Instagram does not recommend political content by default (e.g. [NPR, Mar 2024](https://www.npr.org/2024/03/25/1240737627/meta-limit-political-content-instagram-opt-out)). English help snippets repeating this also appear in search results.

**Negative controls**
- OFFICIAL, Not interested: "The system will no longer show you posts from that author and will attempt to demote similar content in the future" (feed recommendations, 14 Dec 2026). Explore and Reels wording is weaker: "will attempt to filter out similar content". — [Feed Recommendations card](https://transparency.meta.com/features/explaining-ranking/ig-feed-recommendations/); [Explore card](https://transparency.meta.com/features/explaining-ranking/ig-explore/)
- OFFICIAL, its sub-menu (Android, read Dec 2026): don't suggest posts from [account]; don't suggest posts with certain words; snooze all suggested feed posts for 30 days; manage content preferences; "this post made me uncomfortable". — [Hide suggested posts](https://help.instagram.com/423267105807548/)
- OFFICIAL, hidden words for suggestions: comma-separated words, phrases or emojis. Can take **up to 24 hours**. Limits: must match exactly the hashtags used; checks only captions and hashtags; does not hide followed accounts; **does not affect suggested posts on instagram.com**. — [Stop seeing certain words](https://help.instagram.com/682833393310241/)
- OFFICIAL, Interested / Not interested can be given on recommended posts in feed, Reels, Explore or search (2 Mar 2026). — [User control overview](https://transparency.meta.com/en-gb/features/user-control-shape-your-experience-on-meta-platforms/)
- OFFICIAL, Reset suggested content: Content preferences > Reset suggested content. Irreversible; does not change follows or ads; does **not** delete data, which Meta keeps using for other personalization; suggestions re-personalize as you like, share and interact. Lets you review follows first. — [Reset suggested content](https://help.instagram.com/556617736965724)
- OFFICIAL, Sensitive content control: covers Explore, Search, Reels, comments, suggested accounts and feed recommendations, unfollowed accounts only; default Standard. It targets violence, sexual content, regulated goods etc., **not** "low-value" content. — [Sensitive content control](https://help.instagram.com/1055538028699165)

**Following, Favorites, non-profiled option (EU)**
- OFFICIAL: Following shows followed accounts newest first. The Spanish-locale help calls it "una experiencia no personalizada". Android: tap Instagram / "Para ti" > Siguiendo. Computer: Siguiendo, top left. — [Following view](https://help.instagram.com/505299634436870)
- OFFICIAL: Reels ("Following" on the Reels feed) and Stories also have newest-first options. — [Reels card](https://transparency.meta.com/features/explaining-ranking/ig-reels-chaining/); [Stories card](https://transparency.meta.com/features/explaining-ranking/ig-stories/)
- OFFICIAL: Favorites get priority in the main feed and have their own view. — [IG Feed card](https://transparency.meta.com/features/explaining-ranking/ig-feed/)
- COURT (Amsterdam District Court 2 Oct 2025; Court of Appeal 10 Mar 2026): Meta must keep the non-profiled choice until the user changes it, even across sections and app restarts, and make it easily accessible. Penalty cap raised to €10m. Meta said changes shipped 6 Jan 2026, reaching the last ~4% of users by mid-March. The case was brought for Dutch users; the summary does not say whether Spain got the same behaviour. — [Columbia Global Freedom of Expression](https://globalfreedomofexpression.columbia.edu/cases/meta-v-bits-of-freedom/)
- OFFICIAL (EU, 10 Jul 2026): the Commission preliminarily found Instagram's and Facebook's addictive design in breach of the DSA (infinite scroll, autoplay, push notifications, highly personalised recommender) and considers autoplay and infinite scroll should be off by default. Not final. — [European Commission](https://digital-strategy.ec.europa.eu/en/news/commission-preliminarily-finds-addictive-design-instagram-and-facebook-breach-digital-services-act) (read via search summary)

### Inferences
- Removing a topic: remove or "see less" it in Your Algorithm → Not interested on each remaining example, choosing the account and word options → hidden words for predictable vocabulary → skip in under 3 s → unfollow or mute sources. Expect reduction, not disappearance.
- Reset is a last resort: it also discards useful learning, is irreversible, and does not remove data. If the target topics are followed or declared right after it, relearning starts from better material.
- The Following view cannot retrain anything by itself, but following good ML, politics and economy accounts gives a clean feed immediately.
- If Your Algorithm is missing on a Spanish-language account, switching the app language to English is worth testing. This is untested.

### Gaps
- Not confirmed whether Your Algorithm appears in Spanish or on any given Spanish account as of Dec 2026. Needs a look in the user's app.
- No official maximum number of topics found.
- Unknown whether typed political topics (e.g. a Spanish party or politician's name) pass the sensitivity filter. Test it.

## How quickly does the feed adapt, and do the controls really work?

### Takeaway
Adding topics works the same day in Meta's own randomized tests. Suppressing topics works partially and improves over weeks. Independent evidence specific to Instagram is thin, and almost nobody uses Not interested.

### Cited Findings

**Adding a topic — META RESEARCH (CLEAR, 14 Nov 2026 preprint; describes the system behind Your Algorithm)**
- On the day users declared new interests, they received at least one matching video for 79.6% of them (averaged over users who then viewed more than ten videos). — [CLEAR](https://arxiv.org/abs/2611.19110)
- Randomized ablation: the full delivery stack adds 33.5 percentage points to same-day delivery over what would have appeared anyway. Components: dedicated candidate sourcing 13.7, reserved top slots 11.1, ranking boosts 8.7. — [CLEAR](https://arxiv.org/abs/2611.19110)
- For 82.6% of eligible users with a declared interest, that content reached at least 5% of recommendations. An independent AI judge rated 87.2% of sampled matches on-topic. — [CLEAR](https://arxiv.org/abs/2611.19110)
- The boost is described as *temporary* until behaviour accumulates. Heavy recent exposure dampens a topic to avoid flooding, and low exposure triggers fresh supply. — [CLEAR](https://arxiv.org/abs/2611.19110)
- Mixed reception: declared-interest videos had more likes (11.55% vs 9.90%) but 1.6 points more <3 s skips and 10% less dwell. — [CLEAR](https://arxiv.org/abs/2611.19110)

**Removing a topic — META RESEARCH**
- Adding "similarity-aware demotion" to the existing filter reduced the share of suppressed interests that still reappeared by a further 11.8% the same day, 21.8% at 7 days, 15.3% at 14 days and 24.0% at 28 days (randomized). These are *relative to the filter alone*; the absolute reappearance rate is not reported. — [CLEAR, Table A7](https://arxiv.org/abs/2611.19110)

**Behavioural adaptation**
- OFFICIAL (2023): the user embedding is computed at request time from the freshest features, some retrieval sources use the most recent interactions, and rankers can be fine-tuned hourly. — [Engineering at Meta](https://engineering.fb.com/2023/08/09/ml-applications/scaling-instagram-explore-recommendations-system/)
- PRESS (WSJ test, June 2024): newly created accounts for 13-year-olds got sexual Reels in as little as three minutes, and these dominated within 20 minutes of watching them. Meta called it artificial. Fresh accounts have no history, so this is an upper bound on speed. — [WSJ via Yahoo Finance](https://sg.finance.yahoo.com/news/instagram-recommends-sexual-videos-accounts-093000954.html) (search summary only; link returned 404 when opened)

**Independent evidence on controls**
- AUDIT (Knight-Georgetown Institute, Feb 2026, citing US court filings): from Nov 2023 to Apr 2024 only **0.029%** of users used Not Interested. This is usage, not effectiveness, and predates Your Algorithm. — [KGI report PDF, p. 29](https://kgi.georgetown.edu/wp-content/uploads/2026/02/Measuring-Risk_-What-EU-Risk-Assessments-and-US-Litigation-Reveal-About-Meta-and-TikTok-_KGI_2026.pdf)
- PEER-REVIEWED (RecSys '25), as cited by a later preprint: Meta documented 442 signals but only 55 user control options across ten Instagram recommender systems. — [arXiv 2612.30589](https://arxiv.org/html/2612.30589v1), citing [Fabbri & Boratto](https://doi.org/10.1145/3705328.3748074)
- The same preprint notes DSA audits mostly verify that controls exist, not that they work. One older teenager reported the feed changed quickly after liking wanted content (anecdote). — [arXiv 2612.30589](https://arxiv.org/html/2612.30589v1)
- Not Instagram: the often-quoted "88% of unwanted recommendations removed" is about YouTube's homepage. — [arXiv 2612.30589](https://arxiv.org/html/2612.30589v1), citing Liu et al. 2024

**Folklore**
- Relearning after a reset in "3–7 days", "1–2 weeks" or "2–4 weeks": blogs conflict and cite no Meta source, e.g. [Owlstat](https://owlstat.io/blog/reset-instagram-algorithm/), [Viraly](https://viraly.io/blog/how-to-reset-instagram-algorithm). A claimed "68% drop in Reels volume" from an internal study ([Alibaba lifetips](https://lifetips.alibaba.com/tech-efficiency/stop-instagram-reels-suggestions-instantly)) has no corroboration; discard.

### Inferences
- Realistic expectation: declared topics visible the same day; unwanted topics fading over about a month of consistent behaviour.
- A declaration opens the door, but behaviour decides whether it stays: watch and like the first matching videos.
- The tool should measure topic share before and after (day 0, 1, 7, 28), since no independent Instagram benchmark exists.

### Gaps
- No independent controlled audit of Not interested, Reset or Your Algorithm on Instagram was found.
- No official timeline for reset or for Not interested. The only official latency is "up to 24 hours" for hidden words.
- CLEAR is a Meta-authored preprint about its own product; results have not been replicated.

## Do off-platform data, Facebook/Threads activity and Meta AI chats feed recommendations, and does that apply in the EU?

### Takeaway
Threads activity does feed Instagram suggestions, including per the Spanish-locale help page. Facebook data depends on whether the accounts are linked. AI-chat personalization excluded the EU at launch, and no evidence was found of it reaching the EU.

### Cited Findings
- OFFICIAL (Spain locale, read Dec 2026): "Tu actividad en tu perfil de Threads" is listed for both suggested posts and feed order. — [Suggestions](https://help.instagram.com/381638392275939); [Feed order](https://help.instagram.com/1066482030107872)
- OFFICIAL (Jan 2024): EU/EEA/Swiss users can keep Instagram and Facebook connected in Accounts Center, so information is used across them, or manage them separately so it is not. — [Meta Newsroom](https://about.fb.com/news/2024/01/offering-people-more-choice-on-how-they-can-use-our-services-in-the-eu/)
- PRESS (Oct 2025): from 16 Dec 2025 Meta uses AI chats to personalize content and ads; the EU, UK and South Korea were excluded at launch. — [RTÉ/Reuters](https://www.rte.ie/news/business/2025/1001/1536304-meta-to-use-ai-chats-to-personalise-content-and-ads) (search summary)
- PRESS (20 Dec 2026): Meta's Muse agent, in the EU since 7 Dec 2026, announced on 18 Dec an "Interests" connector passing a chat summary to Instagram, shaping Reels now and ads later. It is rolling out in "most regions"; it was absent from a German account on 20 Dec, and Muse's EU privacy policy says conversations are not shared with Meta's ad systems. Meta's Vishal Shah said political beliefs are filtered out. — [Notebookcheck](https://www.notebookcheck.net/Meta-s-Muse-will-use-your-chats-for-Instagram-ads-What-about-the-EU.1484084.0.html)

### Inferences
- If the user has Threads, following and engaging with politics/ML there is a plausible extra lever, and junk engagement there is a leak.
- Muse is not a usable steering lever in Spain today, and would filter political beliefs anyway. Recheck in 2027.

### Gaps
- No source confirms or rules out off-platform data (Pixel, partner sites) for *organic* recommendations; it is documented mainly for ads.
- The 2024 linking options were not re-verified in a live EU account.

## Which controls work on the web and which are mobile-app only? (automation)

### Takeaway
Officially, almost every retraining control is app-only. On instagram.com you get normal engagement signals, the Following view and little else, so a web-based tool can influence recommendations mainly through behaviour.

### Cited Findings

| Control | Computer (instagram.com) | App | Source (all OFFICIAL, read Dec 2026 unless noted) |
|---|---|---|---|
| Following (newest first) | Yes, top left | Yes | [Help](https://help.instagram.com/505299634436870) |
| Not interested / hide suggested post / 30-day snooze | "No está disponible en ordenadores" | Android, iPhone, iPad | [Help](https://help.instagram.com/423267105807548/) |
| Hidden words for suggestions | Not available, and the list has **no effect** on web suggestions | Android, iPhone (page also shows an iPad tab) | [Help](https://help.instagram.com/682833393310241/) |
| Reset suggested content | Not available | Android, iPhone | [Help](https://help.instagram.com/556617736965724) |
| Favorites management | Not available | Android, iPhone, iPad | [Help](https://help.instagram.com/664109784733070) |
| Political content control | Only app steps given | Yes | [Help](https://help.instagram.com/339680465107440) |
| Your Algorithm | Not mentioned; only app-style navigation described | Yes | [Announcement](https://about.instagram.com/blog/announcements/reels-algorithm-control?locale=en_US) |

- AUDIT (preprint, Dec 2026; sessions Nov 2024–Sep 2025): on the web, participants found no "show less"; the nearest option, "I just don't like it", sat inside the Report menu. — [arXiv 2612.30589](https://arxiv.org/html/2612.30589v1)
- OFFICIAL: device platform (web, Android, iOS) is itself a ranking input. — [Suggestions help](https://help.instagram.com/381638392275939)
- PRESS (~2024, unverified now): `instagram.com/?variant=following` opens the Following feed directly. — [How-To Geek](https://www.howtogeek.com/instagram-for-web-still-has-a-chronological-feedif-you-know-how-to-find-it/) (search summary)

### Inferences
- Practical split: the user makes a one-off set of app settings by hand (Political content = Ver más, Your Algorithm topics, hidden words), then the tool supports ongoing behaviour. This needs little or no automation of controls.
- Likes, saves, follows and watch time on the web should feed the same account profile, but no source quantifies whether web behaviour counts equally.
- Do not automate "I just don't like it" through the Report flow without checking what it submits.

### Gaps
- Web availability of Your Algorithm and the political setting was not tested in a logged-in session; absence from help pages is not proof.
- Instagram's terms on automated access, and the detection/ban risk, were outside this brief and not researched. They need checking before building anything that acts on the account.

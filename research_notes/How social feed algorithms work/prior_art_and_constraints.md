# Prior art and practical constraints for a personal feed-retraining tool

Research date: 30 December 2026. Labels: OFFICIAL (platform, regulator or vendor text), COURT, PEER-REVIEWED, PREPRINT, PRESS, NGO, COMMUNITY REPORT (READMEs, store listings, forums; self-reported and not tested). GitHub stars and dates were read from the GitHub API on 30 Dec 2026. No third-party code was run.

Method caveats:
- help.x.com and x.com/tos refused direct fetches. X's Terms are quoted from X Corp's own filing with the New York Attorney General. X's automation help page is quoted only from search-engine extracts.
- Instagram's help pages returned no text. Its Terms are quoted from Meta's NY AG filing for Q3 2025, so later rewording is possible.

## 1. What already exists? Is the idea already done, and what gap remains?

### Takeaway
The idea has been built several times, but nearly always as a tiny, abandoned or unproven project. The strongest direct precedent is a Chinese userscript for Douyin (196 stars). Client-side filtering is far more crowded. No multi-platform tool was found that uses the platforms' own topic controls first and measures whether the feed actually changed. That is the clearest gap.

### Cited Findings

**A. Tools that try to train the platform's recommender (closest to the user's idea)**

| Project | Platform and approach | Activity | What is known |
|---|---|---|---|
| [Douyin-Smart-Feed-Assistant](https://github.com/baianjo/Douyin-Smart-Feed-Assistant) | Douyin web. Userscript; an LLM reads title, author and tags, then likes, ignores or presses "not interested" | 196 stars, 13 forks, created Oct 2025, last push 2 Jun 2026, MIT | See details below |
| [social-media-feed-retrainer](https://github.com/CesarCasanova/social-media-feed-retrainer) | TikTok and Instagram. Selenium on a copied Chrome profile; searches, watches, likes | 0 stars, single day of activity (19 Feb 2026) | README warns of "account restrictions or bans"; no results reported |
| [CTRLFeed](https://github.com/CodeSadhu/CTRLFeed) | YouTube. Extension searches keywords and plays the top video | 0 stars, last push 26 Jun 2025, GPL-3.0 | Tagline is "retrain your feed the way you want it"; roadmap unfinished |
| [youtube-rehab](https://github.com/andrewsiah/youtube-rehab) | YouTube. Muted background tab plays non-political videos, 45 s each | 0 stars, last push 21 Mar 2026 | Claims watch time is the key signal; no measurement |
| [youtube-python-algo](https://github.com/franciscoaiolfi/youtube-python-algo) | YouTube. Selenium attached to real Chrome over the debug port; 90-240 s per video | 1 star, one day (5 Mar 2026) | README advises several consecutive days |
| [AI-Instagram-Agent](https://github.com/DSK-champ/AI-Instagram-Agent) | Instagram Android app, driven by Droidrun plus Gemini; likes 10 posts per interest | 1 star, Jan 2026, hackathon | Described as slow; could not read text inside images |
| [agentic-doomscroller](https://github.com/YasiruRF/agentic-doomscroller) | Instagram Reels. Playwright plus vision LLM; skip, like, comment, save | 1 star, 3 Dec 2026, MIT | README tells users to use "a dedicated or burner Instagram account". Aim is entertainment, not retraining |
| [FeedFlow](https://feedflow-app.netlify.app/) | Commercial extension covering 7 platforms; auto-scrolls and pauses on keyword matches | Live site; CA$4.99 one-off, or $3/month and $29/year | Claims pausing "signals to the platform's algorithm"; no evidence given |
| [Not For You](https://addons.mozilla.org/lt/firefox/addon/not-for-you/) (Ben Grosser) | TikTok. Art project that confuses the recommender | Firefox add-on | Opposite goal: described as an "automated confusion system" |

(All COMMUNITY REPORT.)

Details of the Douyin tool, the most informative precedent (COMMUNITY REPORT, author's own claims, [README](https://github.com/baianjo/Douyin-Smart-Feed-Assistant)):
- Says that using it on the web changed recommendations "to varying degrees" on the same account's other devices, including the phone.
- Also says devices may not fully sync: web and tablet tend towards long horizontal video, mobile towards short vertical video.
- Says it is not suited to growing a new interest from zero; direct search is far more efficient.
- Says several runs may be needed.
- Says test accounts showed no obvious problems but gives no guarantee, and suggests a secondary account for the worried.
- Puts LLM cost at about 1 yuan per 1,000+ judgements.

**B. Client-side LLM filters and rerankers (crowded niche)**
- [Sharp](https://github.com/tshmieldev/sharp): X; plain-language filters with the user's own API key. 36 stars, last push 7 Dec 2026, MIT. It has an optional "Teach X too" feature that marks hidden posts "not interested" on X. The author calls it "the one feature that acts as you on X". This hybrid is the nearest design relative found. (COMMUNITY REPORT)
- [RecAlign](https://github.com/recalign/RecAlign): early LLM filter for X. 254 stars, no push since 4 Dec 2023. (COMMUNITY REPORT)
- [OmniFeed](https://github.com/bird/omni): reranks X with local embeddings; self-described "archived proof-of-concept", Mar 2026. (COMMUNITY REPORT)
- [YtAlgoRebel](https://github.com/7Mik/YtAlgoRebel): reranks YouTube with in-browser embeddings; 1 star, Jun 2026, AGPL-3.0. (COMMUNITY REPORT)
- Others found: [Great Filter](https://chromewebstore.google.com/detail/great-filter/mbifgfgfbnemojmfkckodkikibihcgaj) (YouTube, Reddit, X, HN), [Balon](https://chromewebstore.google.com/detail/lhikcgciemojmeikbkjcgmijlpdjakom), [Algoright AI](https://addons.mozilla.org/en-US/firefox/addon/algoright-ai-social-media/) (YouTube, TikTok, Instagram; on-device), [Unwired](https://github.com/moe18/Unwired). (COMMUNITY REPORT)
- Adoption looks low. Chrome Web Store pages read on 30 Dec 2026 showed about 13 users for [Sharp](https://chromewebstore.google.com/detail/sharp/colokgnfkjacfaahjbionncilmjioedo) and 43 for [Great Filter](https://chromewebstore.google.com/detail/great-filter/mbifgfgfbnemojmfkckodkikibihcgaj). These were machine-extracted, so treat as approximate.
- One developer of a similar filter wrote that [marketing it was hard](https://unpredictabletokens.substack.com/p/a-browser-extension-i-made). (COMMUNITY REPORT)

**C. Hiders and blockers (mature, popular)**
- [Unhook](https://chromewebstore.google.com/detail/khncfooichmfjbepaaaebmommgaepoid): hides YouTube recommendations and Shorts. About 1M Chrome users; version 1.6.9 updated 22 Mar 2026.
- [Rein / remove-youtube-suggestions](https://github.com/lawrencehook/remove-youtube-suggestions): 595 stars, pushed 28 Dec 2026, MPL-2.0. A maintained open-source codebase to study.

**D. Academic work**
- Piccardi et al., *Science*, Nov 2025 (PEER-REVIEWED): an extension intercepted X's web "For You" feed and reranked it with an LLM, [without platform cooperation; 1,256 participants over 10 days](https://arxiv.org/abs/2411.14652v2). It worked only on [desktop Chrome and Edge; reranking added about 3 s on first load; posts were scored with GPT-3.5 Turbo](https://arxiv.org/html/2411.14652v2). This is the best proof that client-side reranking is feasible.
- [Bonsai](https://github.com/Princeton-HCI/bonsai-public) (Princeton HCI): "Intentional and Personalized Social Media Feeds". The public code is a Bluesky feed builder with an email digest; MIT, pushed 4 Oct 2026. It builds a new feed on an open network rather than retraining a closed one.

**E. Platforms' own topic controls (the strongest competitor)**

| Platform | Control | Status |
|---|---|---|
| Instagram | "Your Algorithm": view, add and remove topics | Reels Dec 2025; [Feed, Explore and Reels by June 2026](https://techcrunch.com/2026/06/17/social-medias-next-evolution-user-controlled-algorithms/) (PRESS). [Instagram's page](https://about.instagram.com/blog/announcements/reels-algorithm-control) says globally in English, per a search extract (OFFICIAL) |
| TikTok | Manage Topics sliders (including current affairs); Smart Keyword Filters | [2024 and 2025](https://techcrunch.com/2026/06/17/social-medias-next-evolution-user-controlled-algorithms/) (PRESS) |
| X | Grok-powered Custom Timelines (75+ topics); Snooze Topics | [Apr 2026, Premium, iOS first](https://techcrunch.com/2026/04/22/hands-on-with-xs-new-ai-powered-custom-feeds/); [Snooze on iOS and web](https://www.smartprix.com/bytes/x-rolls-out-custom-timelines-and-snooze-topics-for-premium-users/) (PRESS) |
| YouTube | Custom feeds from text prompts | [English, United States only; needs watch history on; prompts expire after 30 days idle. Videos watched there "may influence your main Home recommendations"](https://support.google.com/youtube/answer/18323430?hl=en) (OFFICIAL) |

**F. Name check** (GitHub plus light web search; not a trademark search)

| Name | Finding |
|---|---|
| unrot | **Taken.** [Unrot: Earn your Screen Time](https://apps.apple.com/us/app/-/id6746537171) is a paid iOS app in the same wellbeing space; also [unrot-project](https://github.com/houselearning/unrot-project) and [unrot.link](https://github.com/remy/unrot.link) |
| feedshift | Used by at least five small repos. One is directly on theme: [FeedShift: Rewiring your Feed](https://github.com/amitjoshi9627/FeedShift) (Reddit, 0 stars, 2025) |
| algofix | Only unrelated tiny repos, e.g. [AlgoFix](https://github.com/valencorrea/AlgoFix) |
| retrain / feed retrainer | [social-media-feed-retrainer](https://github.com/CesarCasanova/social-media-feed-retrainer), 0 stars; generic word |
| reclaim | Generic and crowded, e.g. [antifeed](https://github.com/devclubio/antifeed) uses "Reclaim your focus" |
| bonsai | Taken by the [Princeton project](https://github.com/Princeton-HCI/bonsai-public) |
| change your algorithm | No notable project found on GitHub |

### Inferences
- "Is it done?" In concept, yes. As a maintained, evidence-based tool for Instagram, TikTok, X and YouTube, no such project was found.
- Three gaps look real: (1) a before/after measurement of topic share in the feed; (2) a cross-platform guide or assistant for the native controls; (3) one interest profile shared across platforms.
- Most training projects died within days. Likely causes are fragile page selectors, account risk and no way to prove effect, though none of the authors say so.

### Gaps
- GitHub search matches names and descriptions only, so some projects will be missed. Product Hunt and HN were covered only through general web search.
- No independent test was found showing that any auto-scroll training tool works.
- Availability of Instagram's "Your Algorithm" in Spain or in Spanish was not confirmed.
- No domain, app-store-wide or trademark clearance was done for any name.

## 2. What do the terms of service say, and what are the consequences?

### Takeaway
X and YouTube prohibit automated access outright, and X names browser automation as grounds for permanent suspension. Instagram and TikTok word their bans around automated *collection* or *extraction*, which an LLM-reading tool would likely trigger. Running on one's own account is not an exemption anywhere. Documented legal pressure has targeted people who *distributed* tools more than individual users.

### Cited Findings

**X (strictest)**
- Terms, EU/EFTA/UK version, effective 15 Jan 2026 (OFFICIAL): users may not "access or search or attempt to access or search the Services by any means (automated or otherwise) other than through our currently available, published interfaces"; "crawling or scraping the Services in any form, for any purpose without our prior written consent is expressly prohibited" — [X Corp filing, NY AG](https://ag.ny.gov/sites/default/files/social-media-policy-report/2026-q1q2-x-corp-policy-1.pdf)
- Distribution matters: it is a violation "to facilitate or assist others in violating these Terms, including by distributing products or services that enable or encourage violation of these Terms" — [same filing](https://ag.ny.gov/sites/default/files/social-media-policy-report/2026-q1q2-x-corp-policy-1.pdf) (OFFICIAL)
- Liquidated damages of EUR 15,000 per 1,000,000 posts apply only above 1,000,000 posts in 24 hours — [same filing](https://ag.ny.gov/sites/default/files/social-media-policy-report/2026-q1q2-x-corp-policy-1.pdf) (OFFICIAL). Personal use would be nowhere near this.
- Likes: "Likes must be directly initiated by the authenticated user. Automated, bulk, or indiscriminate liking — including auto-liking by keyword, hashtag, user, or schedule — is prohibited." It names browser extensions — [X developer guidelines](https://docs.x.com/developer-guidelines) (OFFICIAL)
- "Non-API automation (scraping, browser automation) results in permanent suspension." Bulk or automated following is also banned; bookmarking is listed as "Fine for personal/automated use" — [X developer guidelines](https://docs.x.com/developer-guidelines) (OFFICIAL)
- The help page warns that non-API automation "such as scripting the X website" may result in permanent suspension — [X automation rules](https://help.x.com/en/rules-and-policies/x-automation) (OFFICIAL, via search extract)

**YouTube**
- Terms dated 29 Nov 2023, still shown on 30 Dec 2026 (OFFICIAL). Not allowed: "access the Service using any automated means (such as robots, botnets or scrapers) except: (a) in the case of public search engines, in accordance with YouTube's robots.txt file; (b) with YouTube's prior written permission; or (c) as permitted by applicable law" — [YouTube Terms, Spain](https://www.youtube.com/t/terms?gl=ES&hl=en)
- Also not allowed: "cause or encourage any inaccurate measurements of genuine user engagement with the Service" — [YouTube Terms](https://www.youtube.com/t/terms?gl=ES&hl=en) (OFFICIAL). Automated watching or liking plausibly falls here.
- Consequence: YouTube may "suspend or terminate your **Google account**, or your access to all or part of the Service" for material or repeated breach — [YouTube Terms](https://www.youtube.com/t/terms?gl=ES&hl=en) (OFFICIAL). The exposure therefore reaches Gmail, Drive and Photos.
- The fake engagement policy bars raising views or likes "by using automatic systems" — [YouTube Help](https://support.google.com/youtube/answer/3399767?hl=en) (OFFICIAL)

**Instagram / Meta**
- Instagram Terms effective 1 Jan 2025 (OFFICIAL): "You can't attempt to create accounts or access or collect information in unauthorized ways. This includes creating accounts or accessing or collecting information in an automated way without our express permission, regardless of whether such automated access or collection is undertaken while logged-in to an Instagram account." — [Meta filing, NY AG, Q3 2025](https://ag.ny.gov/sites/default/files/social-media-policy-report/2025-q3-meta-platforms-inc-policy.pdf)
- Also: "You can't do anything to interfere with or impair the intended operation of the Service" — [same filing](https://ag.ny.gov/sites/default/files/social-media-policy-report/2025-q3-meta-platforms-inc-policy.pdf) (OFFICIAL)
- Users report a "We suspect automated behavior on your account" warning that can block liking and commenting. Commonly cited triggers are third-party apps holding the login and VPN or IP changes. Some report it [without using any automation](https://superprofile.bio/guides/we-suspect-automated-behavior-instagram) (COMMUNITY REPORT; most sources sell related services)

**TikTok (terms change on 14 January 2027)**
- Terms in force now, "Last updated: July 2026" (OFFICIAL): users may not "extract any data or content from the Platform using any automated system or software that is not provided by TikTok or approved in writing by TikTok"; and may not "engage in inauthentic *commercial* behaviours such as operating spam or impersonation accounts" — [TikTok EEA terms, archive page](https://www.tiktok.com/legal/terms-of-service-eea-archive)
- Terms effective 14 Jan 2027 (OFFICIAL): the extraction clause is unchanged, but the second one now reads "engage in inauthentic behaviours", dropping "commercial"; users also may not "undermine the Platform's operations or security" — [TikTok EEA terms](https://www.tiktok.com/legal/page/eea/terms-of-service/en)
- Community Guidelines, released 25 Aug 2026, effective 24 Sep 2026 (OFFICIAL): "We strictly prohibit automation tools, scripts, or other tricks designed to bypass our systems. These can result in content removal, account bans, or other enforcement." A banned user may not create another account to get around it — [TikTok Integrity & Authenticity](https://www.tiktok.com/community-guidelines/en/integrity-authenticity/)
- TikTok normally gives notice and allows appeal — [TikTok EEA terms, s. 6.2](https://www.tiktok.com/legal/page/eea/terms-of-service/en) (OFFICIAL)

**Enforcement against tools and researchers**

| Case | What happened | Source |
|---|---|---|
| Unfollow Everything (2021) | Extension that automatically unfollowed everyone to empty the feed. Meta's lawyers sent a cease-and-desist and permanently disabled the developer's Facebook and Instagram accounts. It had 2,500 weekly users; he withdrew it | [Developer's account, Knight Institute](https://knightcolumbia.org/blog/facebook-banned-me-for-life-because-i-help-people-use-it-less), [PRESS](https://www.yahoo.com/news/facebook-permanently-banned-developer-made-103544094.html) |
| Zuckerman v. Meta (2024) | Suit seeking legal cover for "Unfollow Everything 2.0". Judge granted Meta's motion from the bench on 8 Nov 2024 because the tool had not been built. Dismissed **without prejudice** 22 Nov 2024. No ruling on legality; case listed "Concluded", no appeal shown | [Knight statement](https://knightcolumbia.org/content/federal-judge-says-challenge-in-zuckerman-v-meta-cannot-go-forward-yet), [case page](https://knightcolumbia.org/cases/zuckerman-v-meta-platforms-inc) (COURT, via plaintiff's counsel) |
| NYU Ad Observatory (Aug 2021) | Meta disabled the researchers' accounts, apps and Pages over an ad-collecting extension with about 16,000 users | [NPR](https://npr.org/2021/08/04/1024791053/facebook-boots-nyu-disinformation-researchers-off-its-platform-and-critics-cry-f) (PRESS), [Meta's statement](https://about.fb.com/news/2021/08/research-cannot-be-the-justification-for-compromising-peoples-privacy) (OFFICIAL) |
| AlgorithmWatch (Jul 2021) | Ended its Instagram study after what it called a "thinly veiled threat" | [AlgorithmWatch](https://algorithmwatch.org/en/instagram-research-shut-down-by-facebook/) (NGO). Meta disputed this: "We did not threaten to sue them" — [Engadget](https://www.engadget.com/algorithmwatch-facebook-shutdown-184729493.html) (PRESS) |

### Inferences
- Risk ranking for automated *actions* on a main account, by strictness of text and cost of loss: X (explicit permanent ban) and YouTube (whole Google account at stake) are worst. Instagram is close behind, with a record of action blocks. TikTok's text is the least explicit, but its guidelines can still reach scripts.
- Automated likes and follows are the worst value: most clearly banned, publicly visible, and they affect other people's metrics.
- Publishing the tool adds a separate risk to the author's own accounts. X's distribution clause and the Barclay case both show this.
- Hiding content already loaded in the user's own browser is lower risk in practice. It is not clearly permitted: collection clauses could still cover sending posts to an LLM.

### Gaps
- No reliable data was found on how often single-user, low-volume automation leads to restrictions. Any probability would be a guess.
- No case was found of a user punished merely for a feed-hiding extension; absence of evidence only.
- No litigation involving AI Forensics was found; it was not searched in depth.
- Whether these clauses are fully enforceable against a consumer in Spain was not researched. This is not legal advice.

## 3. What are the technical options, and does web behaviour carry over to mobile?

### Takeaway
A browser extension in the user's own session is the best fit: it can read, hide, guide and record with the least intrusion. All the automation routes share the same terms problem. Web-to-mobile carry-over is plausible because signals attach to the account, but no controlled study proving it was found.

### Cited Findings

**Web surfaces:** working projects show that Instagram Reels ([agentic-doomscroller](https://github.com/YasiruRF/agentic-doomscroller)), TikTok ([social-media-feed-retrainer](https://github.com/CesarCasanova/social-media-feed-retrainer)), X ([Sharp](https://github.com/tshmieldev/sharp)) and YouTube ([Rein](https://github.com/lawrencehook/remove-youtube-suggestions)) are all usable in a desktop browser. (COMMUNITY REPORT)

**Options compared** (ratings are this note's judgement; sources are for facts)

| Option | Strengths | Weaknesses | Terms exposure |
|---|---|---|---|
| Extension: hide, rerank, label | Real session, no credential sharing, [proven in *Science* study](https://arxiv.org/html/2411.14652v2) | Desktop only; breaks when pages change | Lowest, not zero |
| Extension: guided manual actions (user clicks) | User initiates each action; matches X's "directly initiated" wording for likes | Needs the user's time | Low |
| Extension or userscript: automated actions | Precedent: [Douyin tool](https://github.com/baianjo/Douyin-Smart-Feed-Assistant) | Unproven effect | High |
| Playwright or CDP on a real profile | Flexible, scriptable | Profile copying exposes cookies; fragile | High; X names browser automation |
| Android agent (ADB, accessibility) | Reaches the real mobile feed. Mature frameworks: [mobilerun](https://github.com/droidrun/mobilerun) (10,580 stars), [mobile-use](https://github.com/minitap-ai/mobile-use) (3,504), both active Dec 2026 | Slow, needs a device, costly per step | High |
| Computer-use LLM agent | Least custom code | [About 4,500 (computer) or 6,600 (browser) tokens of tool overhead per request](https://platform.claude.com/docs/en/about-claude/pricing), plus screenshots | High |
| Official APIs | Permitted | Cannot steer the feed (below) | None if rules are followed |
| Private or reverse-engineered APIs | Fast | Barred by X's "published interfaces" clause; security risk | Highest |

**Official APIs**
- X: offers a [reverse-chronological home timeline](https://docs.x.com/x-api/posts/timelines/introduction). Pay-per-use prices: [post read $0.005, like read $0.001, bookmark $0.005 per request](https://docs.x.com/x-api/getting-started/pricing) (OFFICIAL). At 100 posts a day that is about $15 a month (calculation).
- YouTube Data API: watch history [cannot be retrieved](https://developers.google.com/youtube/v3/revision_history); requests have returned empty lists since Sept 2016 (OFFICIAL).

**Which signals move feeds**
- TikTok mobile app, Kaplan et al., May 2026 (PREPRINT, 15 runs on test accounts): "Not interested" cut topic content by [84.4%, from 30.5% to 4.75% of the feed](https://arxiv.org/html/2605.10690), near an unpersonalised baseline. Skipping alone cut it 47.5%.
- Same study: watching topic videos raised their share to [38-44.5%, against a 1.5-8.5% baseline, within 200 videos](https://arxiv.org/html/2605.10690). Topics often returned once the account resumed watching them. Likes and Manage Topics were not tested.
- YouTube, Mozilla 2022 (NGO, 22,722 volunteers): share of unwanted recommendations prevented was [43% for "Don't recommend channel", 29% for removing from history, 12% for dislike and 11% for "Not interested"](https://www.mozillafoundation.org/en/blog/mozilla-investigation-youtubes-dislike-button-other-user-controls-largely-fail-to-stop-unwanted-recommendations/). YouTube disputed the method.

**Does web behaviour carry over to mobile?**
- YouTube: the homepage relies mainly on [watch history](https://support.google.com/youtube/answer/6342839?hl=en), which is held on the signed-in account (OFFICIAL). No page was found that explicitly promises web-to-mobile sync.
- TikTok: "it is [unknown whether the TikTok's behavior is the same across web and mobile devices](https://arxiv.org/html/2605.10690)" (PREPRINT, May 2026).
- AI Forensics ran a study on exactly this ([web vs mobile](https://aiforensics.org/work/unveiling-tiktoks-dual-persona-algorithmic-discrepancies-between-web-and-mobile-platforms)), but the page returned 404 and no results could be read. (NGO)
- Douyin: partial carry-over per the [tool's author](https://github.com/baianjo/Douyin-Smart-Feed-Assistant). (COMMUNITY REPORT; a different app from TikTok)

### Inferences
- "Not interested" looks strong on TikTok and weak on YouTube, so one uniform strategy will not suit every platform. The two studies differ in date and method, so do not compare the percentages directly.
- Retraining is upkeep, not a one-off. The relapse finding means the user's own later viewing will pull the feed back.
- Carry-over is testable: record the mobile feed's topic mix by hand before and after a week of web-only changes.

### Gaps
- No web-to-mobile evidence was found for Instagram or X.
- Whether the native topic controls appear on web was not verified, except X's Snooze Topics. This decides whether an extension can reach them.
- No study measured Instagram's or X's "not interested" effect.

## 4. Client-side alternative: filter, rerank or build a separate digest; what does classification cost?

### Takeaway
Filtering what the user sees works at once and leaves the platform's model alone, but only on desktop web. Classifying text and thumbnails costs well under a dollar per thousand posts, so cost is not a barrier.

### Cited Findings
- Reranking works technically and in effect: in the *Science* study, changing exposure moved out-party feelings by [about 2 points on a 100-point scale](https://arxiv.org/abs/2411.14652v2). (PEER-REVIEWED)
- Reducing some content also cut use by [about 4.7 minutes a day](https://arxiv.org/html/2411.14652v2). (PEER-REVIEWED)
- Digest precedents: [Instagram_digest](https://github.com/vkr1729/Instagram_digest) (finite weekly Reels digest, 1 star, Dec 2026), [UglyFeed](https://github.com/fabriziosalmi/UglyFeed) (LLM-filtered RSS, 325 stars, active Dec 2026), and [Bonsai](https://github.com/Princeton-HCI/bonsai-public)'s email digest. (COMMUNITY REPORT)
- Claude Haiku 5.5: [$0.10 per million input tokens and $0.50 output; half that in batch](https://platform.claude.com/docs/en/about-claude/pricing). (OFFICIAL)
- Gemini video input: [about 100 tokens per second at default resolution, about 300 at high](https://ai.google.dev/gemini-api/docs/video-understanding). (OFFICIAL)

**Estimated cost per 1,000 posts at Haiku 5.5 rates** (own calculation; token counts are assumptions)

| Input | Assumed tokens in / out | Cost per 1,000 |
|---|---|---|
| Caption, author, tags | 500 / 50 | about $0.075 |
| Plus transcript | 1,000 / 50 | about $0.125 |
| Plus one thumbnail | 1,500 / 50 | about $0.175 |

- Browser agent for comparison: one step of roughly 10,000 input tokens on [Sonnet 5.6 at $2 per million](https://platform.claude.com/docs/en/about-claude/pricing) is about $0.02 uncached. Several steps per post makes it hundreds of times dearer than classification (estimate).

### Inferences
- Classify cheaply first (caption and author), then use the thumbnail or transcript only for unclear cases. Sharp already describes images [only when they matter](https://github.com/tshmieldev/sharp).
- Local embeddings remove both cost and the privacy problem of sending a feed to a third party; YtAlgoRebel and OmniFeed show the pattern.
- A digest from RSS, YouTube channels, newsletters and the X API gives AI, economics and politics content with almost no terms risk. It does not fix the phone feed.

### Gaps
- Current Gemini per-token prices were not extracted.
- No accuracy benchmark was found for classifying short videos by topic from caption and thumbnail alone.
- Whether transcripts can be read on each platform within its terms was not verified.

## 5. Which EU legal levers help the user?

### Takeaway
EU law guarantees a non-profiled feed option and access to one's own data, but not a right to a feed tuned to chosen topics. The Dutch win over Meta covers Dutch users only and is reportedly before the Supreme Court. For personal data, manual export is realistic; the TikTok and Meta portability APIs are built for businesses.

### Cited Findings

**DSA**
- Art. 27(1): platforms must state in their terms the main parameters of their recommenders and any options to change them. Art. 27(3): where several options exist, users must be able "to select and to modify at any time their preferred option", and this must be "directly and easily accessible" — [Art. 27 text](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_27.html)
- Art. 38: very large platforms must offer "at least one option for each of their recommender systems which is not based on profiling" — [Art. 38 text](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_38.html)
- TikTok announced in Aug 2023 that EU users can turn personalisation off and see [popular content from their region](https://newsroom.tiktok.com/en-eu/fulfilling-commitments-dsa-update). (OFFICIAL)
- YouTube: with watch history off and little prior history, [Home recommendations are disabled](https://techcrunch.com/?p=2580618) (PRESS, Aug 2023). This works as a reset.

**Bits of Freedom v. Meta (Netherlands)**
- 2 Oct 2025, Amsterdam District Court, preliminary relief (COURT): Meta breached DSA Arts. 27(3) and 38, and making users re-select each session was a dark pattern under Art. 25. The non-profiled choice must persist and be easy to reach — [DSA Observatory](https://dsa-observatory.eu/2026/07/30/ineffective-by-design-bits-of-freedom-vs-meta-at-the-forefront-of-enforcing-user-control-for-recommender-systems-under-the-dsa/)
- 10 Mar 2026, Amsterdam Court of Appeal (COURT): upheld in substance; maximum penalty raised from EUR 5m to EUR 10m. Meta had dropped all objections except urgency — [judgment, English translation](https://www.bitsoffreedom.nl/wp-content/uploads/2026/03/Court_of_Appeal_Amsterdam_%E2%80%93_Judgment__March_10_2026__%E2%80%93_Meta_Ireland_vs__Bits_of_Freedom.pdf), [DSA Observatory](https://dsa-observatory.eu/2026/07/30/ineffective-by-design-bits-of-freedom-vs-meta-at-the-forefront-of-enforcing-user-control-for-recommender-systems-under-the-dsa/). [Columbia's database](https://globalfreedomofexpression.columbia.edu/cases/meta-v-bits-of-freedom/) records "Affirmed in Part, Reversed in Part", apparently because of the penalty change.
- Scope: **Dutch users only**. Spain keeps the older interface — [DSA Observatory](https://dsa-observatory.eu/2026/07/30/ineffective-by-design-bits-of-freedom-vs-meta-at-the-forefront-of-enforcing-user-control-for-recommender-systems-under-the-dsa/)
- Further appeal: Meta reportedly filed for cassation at the Dutch Supreme Court (reported 21 May 2026) — [DSA Observatory](https://dsa-observatory.eu/2026/07/30/ineffective-by-design-bits-of-freedom-vs-meta-at-the-forefront-of-enforcing-user-control-for-recommender-systems-under-the-dsa/). Single source; a separate search did not confirm it, and no outcome was found.

**European Commission**
- Jan 2026: extended its investigation of X's [recommender-system risk duties](https://digital-strategy.ec.europa.eu/en/news/commission-investigates-grok-and-xs-recommender-systems-under-digital-services-act) (OFFICIAL). The EUR 120m fine of Dec 2025 concerned [blue ticks, ads and researcher data](https://digital-strategy.ec.europa.eu/en/news/commission-fines-x-eu120-million-under-digital-services-act), not the feed.
- Jul 2026: preliminary findings against Meta on addictive design; no guidance yet on Art. 27(3) — [DSA Observatory](https://dsa-observatory.eu/2026/07/30/ineffective-by-design-bits-of-freedom-vs-meta-at-the-forefront-of-enforcing-user-control-for-recommender-systems-under-the-dsa/)

**Data portability (DMA Art. 6(9)): can an individual get their own watch history?**
- Gatekeepers must give users, and third parties they authorise, free, continuous and real-time access — [European Commission](https://digital-markets-act.ec.europa.eu/developer-portal/end-user-data-portability_en) (OFFICIAL)

| Platform | Data | Can a solo developer use the API? |
|---|---|---|
| Google / YouTube | [`dataportability.myactivity.youtube`](https://developers.google.com/data-portability/user-guide/scopes): "Move a copy of your YouTube activity" (Restricted scope); up to [180 days per authorisation, free](https://digital-markets-act.ec.europa.eu/developer-portal/end-user-data-portability_en) | **Possibly.** Google says ["Personal mode" apps, limited to the creator's own account, need no verification](https://support.google.com/cloud/answer/13464323?hl=en). But the [API policy](https://developers.google.com/data-portability/policy) approves only moving data to another service. Compatibility untested |
| TikTok | [Watch History (date, link, title) and Like List](https://developers.tiktok.com/docs/en/data-portability-data-types), under Activity | **Unlikely.** Must be ["genuine companies or services"](https://developers.tiktok.com/docs/en/data-portability-api-faq), with an [organisation name, website and matching email domain](https://developers.tiktok.com/docs/en/data-portability-api-application-guidelines) |
| Meta | Push transfers to approved destinations through Export Your Information | **Unlikely.** Needs a [verified Business Manager account and Meta review](https://developers.facebook.com/documentation/data-portability/onboarding-guide) |
| X | Not among the gatekeeper APIs reviewed | Not applicable |

(All OFFICIAL.)
- Manual route: [Google Takeout](https://takeout.google.com/) is Google's own export tool alongside the API ([policy](https://developers.google.com/data-portability/policy)); Meta offers an [end-user download](https://www.facebook.com/help/1701730696756992). (OFFICIAL)

**GDPR right to object**
- Art. 21(1): a person may object "on grounds relating to his or her particular situation" to processing, including profiling, based on public interest or legitimate interests. The objection is absolute only for direct marketing — [Art. 21 text](https://gdpr-info.eu/art-21-gdpr/)
- Art. 21(5) lets people exercise this right "by automated means using technical specifications" — [Art. 21 text](https://gdpr-info.eu/art-21-gdpr/)

### Inferences
- These levers switch profiling *off*. They do not steer it towards AI, economics or politics. Their best use here is as a reset, a baseline for measurement, or an alternative feed.
- Exports are the cleanest way to measure progress: classify last month's watch history by topic, change settings, then compare. This needs no automation of the platform.
- An Art. 21 objection depends on the platform's legal basis. If a feed runs on contract or consent, Art. 21(1) would not apply.

### Gaps
- Current non-profiled options and menu paths for X, YouTube and Instagram in Spain were not verified.
- No Spanish ruling or regulator decision on recommender choice was searched for or found.
- The exact fields in Meta's export, and whether it lists viewed Reels, were not verified.
- Status of the Commission's TikTok addictive-design case was not confirmed.

## 6. What does this imply for a responsible design?

### Takeaway
Start with measurement, native controls and client-side filtering, and keep a human making every click that acts on the account. This captures most of the value at low account risk.

### Cited Findings
- Explicit user signals can work: ["Not interested" removed most topic content on TikTok](https://arxiv.org/html/2605.10690). (PREPRINT)
- X permits a tool where the [user taps the like button themselves, but not one that auto-likes](https://docs.x.com/developer-guidelines). (OFFICIAL; written for API apps)
- Some projects in this area tell users to use a [burner account](https://github.com/YasiruRF/agentic-doomscroller) (COMMUNITY REPORT). That does not help here: a burner's training does not reach the user's real feed.

### Inferences
Suggested order, lowest risk first:
1. **Measure.** Import official exports and classify them locally to give a topic-share baseline.
2. **Native controls.** A checklist with deep links to Your Algorithm, Manage Topics, keyword filters, Snooze Topics and history cleaning.
3. **Client-side filter.** An extension that hides or labels off-topic posts on desktop.
4. **Guided session.** The tool suggests searches, accounts to follow and posts to mark "not interested"; the user performs each action.
5. **Digest.** Chosen topics from RSS, newsletters, YouTube channels and the X API.
6. **Automated actions.** Not recommended on a main account. If ever offered, it should be off by default, exclude likes, follows and comments, and state plainly that it breaches X's and YouTube's terms and may cost the account.

If the tool is published, steps 1-5 also keep the author furthest from the distribution risk described in section 2.

### Gaps
- No evidence compares these steps for effectiveness. The first useful experiment is native controls alone against native controls plus guided sessions, scored on topic share.

# What you watch trains your feed

*State of play on 30 December 2026.*

**Your feed reacts to what you watch, not only to what you like or share.** Instagram, TikTok and X all record time spent and fast skips alongside likes, follows and "Not interested". Searches are a weaker case: on TikTok they work when you then watch the results, on X the search input is switched off by default in the published code, and Instagram does not document any effect. A topic can be cut sharply by rejecting it every time and never lingering on it, but no platform documents a permanent delete switch. If you go back to watching the junk, it often returns. Your 100-video idea is about the right size to start a shift on TikTok, not to finish one, and no published test was found on established personal accounts on Instagram, TikTok or X. Automating it carries real account risk, highest on X and YouTube. YouTube is the platform most worth adding, followed by Bluesky.

## Direct answers to your questions

**How do the algorithms work?** Each app gathers candidate posts, predicts what you will do with each one (watch, skip, like, share, reject), and ranks them by a combined score. The predictions come from your own past behaviour and from people who behave like you.

**Do views count?** Yes, on all three. In TikTok tests, bots that never liked, commented, followed or shared still moved a topic from 8.5% to 44.5% of the feed, after watching 25 search results and then watching only matching videos ([Kaplan et al., preprint](https://arxiv.org/abs/2605.10690)).

**Do searches count?** Treat a search as a way to find good videos to watch. The evidence for typing a query and leaving is weak or absent on all three.

**Can a topic disappear?** It can become rare. Explicit rejection, repeated on every example, beats skipping in most tests. Word filters and blocks are firmer because they remove matching posts instead of lowering a prediction.

**Which platforms to add?** YouTube first, Bluesky second. Reddit needs a one-time setup, LinkedIn suits manual coaching, and Threads and Facebook can wait.

### How to read the evidence labels

*Official* means the company or a regulator said it. *Code* means published source code, which shows what a system can do but not its measured effect. *Peer-reviewed* and *preprint* are studies with and without completed independent review. *Company research* is written by the platform's own staff. *Court/leak* and *press* are second-hand. "Bot study" means an audit using automated test accounts, usually new ones with a single interest, so they probably react faster than yours will.

## Every platform weighs behaviour, but the controls differ

The sources for each cell are in the platform sections below.

| | Instagram | TikTok | X | YouTube |
|---|---|---|---|---|
| **Watching / dwelling** | Strong, official | Strongest in the newest direct test | Counts; reading an opened post matters more since September 2026 | Main basis of Home |
| **Fast skip** | Under 3 s is a modelled signal | Helps, usually weaker than "Not interested" | Weak negative | Counts in Shorts |
| **Like** | Official top-three signal | Helps; web likes may not register | Counts | Counts |
| **Share** | Top-three signal; use limited by privacy law | Official signal, size untested | High weight on predicted shares | Counts, size unknown |
| **Follow** | Counts | Studies conflict | Clearest effect in a 2024 test | Small effect in a 2024 test |
| **Search** | Undocumented | Works with watching afterwards | Off by default in code | Official yes; no significant effect in one test |
| **"Not interested"** | Official; effect not independently measured | -84% in one bot experiment | Large negative weight; effect unmeasured | -88% (bots) vs 11% (real users) |
| **Best native control** | Your Algorithm; political content setting | Keyword filters; Manage topics | Muted words; Lists; Snooze (Premium) | Delete history; "Don't recommend channel" |
| **Web or app** | Most controls app-only | Most controls documented for app only | Several work on web; current menus unverified | Mostly usable on web, except Shorts limits |
| **Automation terms** | Automated access or collection banned without permission | Automated extraction banned | Browser automation: permanent suspension | Automated access banned; Google account at stake |

Two patterns stand out. Watching counts on every platform, and it is also the signal you give by accident. The strongest topic controls sit in the phone apps for Instagram and TikTok, where a browser tool cannot reach them.

## Instagram lets you declare topics, mostly in the app

**Signals.** Instagram's head, Adam Mosseri, named **watch time, likes and sends** as the top three in January 2025, with sends mattering slightly more for content from accounts you don't follow ([official, via Social Media Today](https://www.socialmediatoday.com/news/instagram-shares-algorithm-insights-2025/738034/)). Meta's own page for Reels lists watching under 3 seconds, watching longer than most viewers do, commenting, resharing and following among its predictions ([official](https://transparency.meta.com/features/explaining-ranking/ig-reels-chaining/)). Meta publishes no weights, so any "a send is worth five likes" figure has no primary source.

Passive viewing creates false interests. In Meta's own study, 41% of the inferred interests that users rejected came from content "viewed without personal interest" ([company preprint](https://arxiv.org/abs/2611.19110)).

**Searches.** No official statement was found that a search changes Reels, Explore or the main feed. Watching and saving what you find afterwards does count, as ordinary behaviour.

**Your Algorithm.** This control lets you type topics you want more or less of. Since 10 June 2026 it covers Feed, Reels and Explore, "globally in English" ([official](https://about.instagram.com/blog/announcements/reels-algorithm-control?locale=en_US)). Nobody has confirmed that it appears on Spanish-language accounts. In Meta's tests, users received at least one matching video the same day for **79.6%** of newly declared interests, on average ([company preprint](https://arxiv.org/abs/2611.19110)). The boost is temporary until your behaviour backs it up.

**Politics.** Older articles saying Instagram hides political content by default are out of date. The current setting offers "Ver menos", "Estándar" and "Ver más" ([official, Spain help page](https://help.instagram.com/339680465107440)). For your goals, "Ver más" is the relevant choice.

**Removal.** "Not interested" on a recommended feed post stops that author and "will attempt to demote similar content" ([official](https://transparency.meta.com/features/explaining-ranking/ig-feed-recommendations/)). Hidden words check only captions and hashtags, can take up to 24 hours, and do not affect suggestions on the website ([official](https://help.instagram.com/682833393310241/)). The full reset is irreversible, and Meta keeps the underlying data ([official](https://help.instagram.com/556617736965724)). No independent test of any of these controls was found.

**What this means for you.** Instagram has the most direct way to declare topics, but it lives in the phone app. A web tool can influence Instagram mainly through ordinary viewing and liking. "Not interested" is officially unavailable on computers ([official](https://help.instagram.com/423267105807548/)).

## TikTok learns fastest, and easy content wins

**Signals.** TikTok says interactions, which may include watch time, generally outweigh other factors ([official](https://www.tiktok.com/support/faq_detail?id=7655285288050104852)). The European Commission, which had internal documents, goes further. Its preliminary finding says the algorithm prioritises viewing time "over their choice to see less of certain content" ([official, not final, November 2026](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2361)).

**Follow or watch?** The studies disagree, and method explains much of it:

| Study | Data | Finding |
|---|---|---|
| [Boeker & Urman](https://arxiv.org/abs/2201.12271) (peer-reviewed) | Bots, 2021 | Follow, then watch, then like |
| [Vombatkere et al.](https://arxiv.org/abs/2403.12410) (peer-reviewed) | 347 real users, 2020-2022 | Follows and likes most linked to personalisation; correlation only |
| [Mosnar et al.](https://arxiv.org/abs/2504.18140) (preprint copy read) | Bots, 2025 | Watch, then follow |

I give most weight to the newest direct test, which agrees with the Commission's finding. It has a flaw, though: likes and follows made on the website were often missing from TikTok's own records, so they may have been undercounted. Watching remains the safer bet; follows are useful but uncertain.

**Speed.** Amplification began after an average of about **66 videos for gaming, 140 for food and 93 for both together** ([Baumann et al., preprint](https://arxiv.org/abs/2503.20231)). A hundred videos therefore sits near the starting point. Most tests used 200 or more.

**The crowding problem.** This matters most for you. Accounts seeded with US politics alone reached roughly 60-80% political content. When a serious topic other than US politics was paired equally with cooking, cooking took over almost completely ([Pecher et al., preprint](https://arxiv.org/abs/2603.20723)). The same study saw temporary dips to about 20% on-topic, so one bad day does not mean failure. Mixing even harmless entertainment into retraining could swamp machine learning or economics. None of these studies covered Spain or your topics.

**Searches.** Two studies seem to conflict. One found that harmful-keyword searches alone barely moved the feed afterwards ([preprint](https://arxiv.org/abs/2608.17583)). Another reported that one search left a "lasting footprint", but its bots also watched 14 of the results for 10-15 seconds each ([preprint](https://arxiv.org/abs/2604.14832)). Both fit the same reading: the watching carries the effect. Both used sensitive topics, which TikTok may handle differently.

**Removal.** In one cooking experiment, the topic's share was 30.5% if watching continued, 16% with skipping and **4.75% with "Not interested"** ([Kaplan et al., preprint](https://arxiv.org/abs/2605.10690)). Skipping did just as well in 5 of the 15 runs across three topics. Keyword filters remove videos containing your chosen words, with a documented limit of 100 ([official](https://www.tiktok.com/support/faq_detail?id=7543604779394832952)). Sliders "won't eliminate any topics entirely", and the topics named publicly include current affairs, but not AI or economics ([official](https://newsroom.tiktok.com/en-ie/ie-for-you-feed-controls)).

**Web versus app.** Watching on tiktok.com clearly shapes the feed served there. Likes and follows made there may not count. Filters, sliders and the refresh button have only app instructions, which does not prove the website lacks them. The documented web route to "Not interested" runs through the Report menu ([official](https://www.tiktok.com/support/faq_detail?id=7636670088171035157)), which makes it a poor thing to use in bulk.

**Regulation could change this.** On 17 December 2026 the Commission fined TikTok €1.91 billion over addictive design and ordered it to disable features such as infinite scroll ([official, final decision](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2854)). TikTok says it will appeal ([press](https://techcrunch.com/2026/12/17/tiktok-fined-2b-by-eu-over-harmful-impact-of-its-addictive-design/)). In the separate case, the Commission wants viewing time disabled as a signal. If that happens, a strategy based only on watching would lose power.

## X publishes its code, and rejection weighs heavily

**Signals.** X is the only one of the three with public ranking code. Its model reads up to 2,048 of your past interactions and predicts what you will do with each post. Published weights then multiply those predictions ([code, 24 December 2026](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/params/param.rs)):

| Predicted action | Weight |
|---|---|
| Share by copying link | 20.0 |
| Reply | 5.0 |
| Follow author | 4.0 |
| Like | 0.708 |
| Scroll past | -0.02 |
| Mute author | -58.8 |
| "Not interested" | -61.8 |

These numbers do not mean one rejection cancels 87 likes. X warns that each weight multiplies *your own predicted probability*, and rare actions get large weights because they are rare ([official](https://github.com/xai-org/x-algorithm/blob/303c941/README.md#august-14th-2026)). They show what X optimises for, not which of your actions teaches it fastest. The figures change often, and blog posts citing "reply = 13.5" use obsolete 2023 values.

**Views and searches.** Time spent counts, including on outrage you never like. Search input exists in the code but is **off by default** ([code](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/query_hydrators/recent_search_queries_query_hydrator.rs)). There is also an unresolved point: a code comment says actions have ranking impact only on posts served in the Home timeline ([code](https://github.com/xai-org/x-algorithm/blob/303c941/xai-value-model/scoring.rs)). That comment may concern a post's overall ranking, not your personal feed. Until tested, acting on good posts inside For You is safer than acting on search results.

**Responsiveness.** The one controlled test found, from mid-2024, called X "rarely responsive to user actions". Follows had the clearest effect, and repeated engagement with political posts eventually backfired ([Habib et al., preprint](https://arxiv.org/abs/2407.07227)). It predates the current system, so treat it as a warning.

**Removal.** Muted words remove any post whose text matches, before ranking, but they do not read images or video ([code](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/filters/viewer_muted_keyword_filter.rs)). Snooze Topics hides a topic for 24 hours and requires Premium ([press](https://techcrunch.com/2026/04/22/hands-on-with-xs-new-ai-powered-custom-feeds/)). The code also drops posts with no topic label while a snooze is active, so niche posts you want can vanish too ([code](https://github.com/xai-org/x-algorithm/blob/303c941/home-mixer/filters/topic_ids_filter.rs)). X's topic list includes AI, politics and the economy, but nothing specific to Spain.

**What this means for you.** On X, *who you follow* is probably a sturdier lever than likes. Lists and the "Recent" version of Following avoid the For You ranking altogether. That suits politics, where engagement ranking has favoured angry, hostile posts ([Milli et al., peer-reviewed, older system](https://arxiv.org/abs/2305.16941)).

## Topics fade with repeated rejection, not one click

### Why "Not interested" scores both 88% and 11%

Both famous figures are about **YouTube**, not TikTok or Instagram, and they measure different things.

| | Bot study | Mozilla |
|---|---|---|
| Result | 88% reduction | 11% prevented |
| Who | Test accounts with one planted interest | 22,722 volunteers with ordinary, mixed histories |
| Action | Button pressed repeatedly | Occasional rejections |
| Measured | Topic's share of the homepage | Videos similar to one rejected video |
| Status | [Peer-reviewed, 2022 data](https://arxiv.org/abs/2307.14551) | [NGO audit, 2021-22 data](https://assets.mofoprod.net/network/documents/Mozilla-Report-YouTube-User-Controls.pdf); YouTube disputed it |

The likely explanation is that repetition and focus matter, and that an account with years of history resists more. That is an inference; no study tested both conditions together. TikTok's -84% comes from another bot study, so it probably flatters what a real account would see. In Mozilla's data, "Don't recommend channel" (43%) and deleting from watch history (29%) beat "Not interested".

### What the evidence supports

The best-supported combination has four parts: filter predictable words, reject every example that leaks through, leave at once without watching, and block repeat sources. Commenting "show me less" probably backfires, because comments count as engagement ([study of 30 young Instagram users](https://arxiv.org/abs/2612.30589)). Opening junk in order to dislike it has the same problem.

Giving the feed something else to show is sensible, but the TikTok removal test did not include a replacement topic. "Addictive junk" is also harder to target than cooking or betting, because it is a style and not a subject. No study found here validated a classifier for it.

## Relapse is the main threat to any retraining

**If you keep watching junk, expect it to come back.** The bot and you feed the same profile. After 200 videos of suppression, TikTok test accounts resumed watching the old topic for another 200. It returned in **11 of 15 runs after skipping, and 5 of 15 after "Not interested"** ([Kaplan et al., preprint](https://arxiv.org/abs/2605.10690); totals added up from its three topics). Explicit rejection lasts longer but is not permanent.

Volume matters too. In donated data from 2020-2022, TikTok users watched a median of about 90 videos a day ([Zannettou et al., peer-reviewed](https://arxiv.org/abs/2301.04945)). A weekly 100-video session is roughly one day of normal use, set against six days of whatever else you watch.

The closest real-world test of your idea is encouraging. A browser extension played news videos in the background for 2,142 YouTube users over two weeks. News rose from **7.9% to 16.4% of recommendations**, and stood at 19.0% the week after it stopped. News viewing also rose, then partly fell back. Simply reminding people to watch news had no significant effect ([Yu, Haroon et al., peer-reviewed](https://escholarship.org/uc/item/76s0z240)). Small, repeated doses mixed into normal use worked. But it added a topic, did not remove junk, and followed people for only one week afterwards.

A better feed may also hold you longer. In a large field experiment on an unnamed short-video app, a campaign meant to reduce late-night use increased it ([preprint](https://arxiv.org/abs/2606.08265)). If the aim is less compulsive use, time spent needs measuring as well as topics.

No published half-life in days exists for any of the three platforms, and nobody has tested a bot training one way while its owner watches the other.

## Automated actions put your real accounts at risk

Using your own account is not an exemption in any of the terms reviewed. This is a reading of the terms, not legal advice.

**X** is the clearest. "Non-API automation (scraping, browser automation) results in permanent suspension", and likes "must be directly initiated by the authenticated user" ([official](https://docs.x.com/developer-guidelines)). The official route is closed too: follows and likes were removed from self-serve API access in April 2026 ([official](https://docs.x.com/changelog)).

**YouTube** bans automated access, and a breach can cost you the **whole Google account**, including Gmail ([official](https://www.youtube.com/t/terms?gl=ES&hl=en)).

**Instagram** bans "accessing or collecting information in an automated way" without permission, logged in or not ([official, 2025 terms](https://ag.ny.gov/sites/default/files/social-media-policy-report/2025-q3-meta-platforms-inc-policy.pdf)).

**TikTok** bans automated extraction of content. Terms taking effect on 14 January 2027 also widen a ban on "inauthentic commercial behaviours" to all "inauthentic behaviours" ([official](https://www.tiktok.com/legal/page/eea/terms-of-service/en)). In one audit, 5 bots were banned during the run and 15 afterwards, with faulty proxies a suspected cause ([Mosnar et al.](https://arxiv.org/abs/2504.18140)).

No reliable figure exists for how often light, single-user automation gets punished, so any percentage would be a guess. Publishing a tool adds a separate risk: Meta permanently disabled the accounts of the developer behind Unfollow Everything, an extension that emptied people's Facebook feeds ([developer's account](https://knightcolumbia.org/blog/facebook-banned-me-for-life-because-i-help-people-use-it-less)).

The practical trade-off looks like this:

| Approach | Effect on the phone feed | Account risk |
|---|---|---|
| Native controls, set by hand | Direct | None identified |
| Tool suggests, you click | Same signals as normal use | Low |
| Tool hides junk in your browser | None directly; stops you feeding it | Lower, not zero |
| Tool watches, likes or follows for you | Plausible, partly proven | High |

EU law does not solve this. The Digital Services Act requires large platforms to offer a feed not based on profiling ([Article 38](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_38.html)). That can switch personalisation off, but it does not give you the right to a feed tuned to your topics.

## The idea exists, but nobody has shown it works

Several small projects already try this. The strongest precedent found is a [Chinese userscript for Douyin](https://github.com/baianjo/Douyin-Smart-Feed-Assistant), TikTok's sister app, with 196 GitHub stars. An AI model reads each post's title, author and tags, then likes, ignores or rejects it. Its author says web use changed phone recommendations "to varying degrees", and that direct search is far more efficient for starting a new interest. Those are untested claims. A [Selenium project for TikTok and Instagram](https://github.com/CesarCasanova/social-media-feed-retrainer) does nearly what you describe, but shows one day of activity and no results.

Filtering is better proven than training. In a study in *Science*, an extension reordered X's web feed for 1,256 people using an AI model, without X's cooperation ([peer-reviewed; preprint read](https://arxiv.org/abs/2411.14652)). [Sharp](https://github.com/tshmieldev/sharp), an open-source X filter, combines both approaches by optionally marking hidden posts "not interested". That option is an automated action, so X's rules above are relevant to it.

No tool was found that works across platforms, uses native controls first and **measures whether the feed changed**. That is the clearest gap.

## YouTube is the best addition; Bluesky is the easiest

| Platform | Verdict | Deciding reason |
|---|---|---|
| **YouTube** | Add | Junk Shorts and strong long-form share one account; best evidence |
| **Bluesky** | Add if you want a custom feed | You can build your own ranking openly |
| **Reddit** | One-time setup | The Following tab shows only what you joined |
| **LinkedIn** | Manual checklist | Good for AI; bans extensions and AI agents that automate activity |
| **Threads** | Wait | Topic controls not launched in Spain |
| **Facebook** | Skip for now | Spanish availability unconfirmed |

These verdicts are my judgement; how well each platform covers your topics was not measured.

**YouTube** says Home "primarily relies on your watch history" and that searches influence future recommendations ([official](https://support.google.com/youtube/answer/16089387?hl=en)). Its engineers describe a model reading the last few thousand watches plus 50 searches, refreshed about daily ([company preprint](https://arxiv.org/abs/2606.25147)). Yet a 2024 bot test found search had no significant effect on Home, against +21.2% for viewing ([Habib et al., preprint](https://arxiv.org/abs/2407.07227)). Searching is an input, but watching does the work. You can delete junk from your history, a lever with no confirmed equivalent on the other three. Keep history switched on, because without it Home stops recommending. Use long-form for politics: Shorts sequences seeded with sensitive political topics drifted toward entertainment ([preprint](https://arxiv.org/abs/2507.04605)). Prompt-based custom feeds are limited to [English in the United States](https://support.google.com/youtube/answer/18323430?hl=en).

**Bluesky** lets anyone run a feed as a small web service ([official](https://raw.githubusercontent.com/bluesky-social/feed-generator/main/README.md)). Its likely weakness is how much Spanish politics and economics is posted there.

**Reddit** is a poor base for code. RSS ended in November 2026 and public API access ends in March 2027 ([press](https://techcrunch.com/2026/09/30/reddit-is-killing-rss-feeds-ending-public-api-access-because-of-ai-bots/)).

## What to test on your own accounts first

These unknowns would change your per-platform strategy, and most can be checked by hand.

| Question | Simple check | What it decides |
|---|---|---|
| What is your feed made of now? | Label 100+ posts per app over several days | Whether anything later worked |
| Do you have Your Algorithm in Spain? | Look in the app, first in Spanish, then in English | Whether Instagram needs behaviour training at all |
| Does it accept Spanish politics? | Type party and politician names | Whether politics needs another route |
| Do web actions reach the phone? | One week of web-only activity, then label the phone feed | Whether a browser tool is enough |
| Do TikTok web likes register? | Like on the web, then request your data export | Which device to use |
| Does search alone do anything? | Search without opening results, then relabel | Whether to build around searches |
| How fast does junk return? | Relabel at days 1, 7 and 28 with normal use | How often retraining must repeat |
| Are controls enough alone? | Two weeks of native controls before adding sessions | Whether automation is worth its risk |

**Web-to-phone carry-over deserves the earliest test.** It is plausible, since signals attach to your account, but no controlled study with readable results was found for Instagram, TikTok or X. TikTok researchers call it unknown ([Kaplan et al.](https://arxiv.org/html/2605.10690)). Instagram lists the device platform as a ranking input ([official](https://help.instagram.com/381638392275939)), so web and phone feeds may differ even on one account.

Change one thing at a time, and judge by topic share over 100 or more posts. TikTok data shows little change in the videos right after a single like or share ([Masood et al., peer-reviewed](https://arxiv.org/abs/2503.20030)).

## Conclusion

The research shifts the question from "how do I train the algorithm?" to "how do I stop untraining it?" Starting a new interest is comparatively easy. Holding it depends on what you do for the rest of the week, and no scheduled session controls that. Hiding or limiting junk therefore belongs in the retraining decision, because it protects the signal.

The platforms also call for different strategies. Instagram favours declaring topics, TikTok favours disciplined watching and rejecting, X favours choosing sources, and YouTube favours cleaning your history. The two riskiest places to automate, X and YouTube, are also where more of the manual controls appear to be reachable from the web. That weakens the case for automating them before you know what the manual controls achieve.

---

**Limits of this report.** No logged-in account was tested. Most TikTok studies used new accounts located in the US. The cited help pages were read in December 2026 and may change. X's own help pages could not be opened, so its automation rules come from its developer guidelines, and its menu wording is unconfirmed. The *Science*, Mosnar and some other published papers were read as preprints.

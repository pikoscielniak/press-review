## In one sentence

An engineer who moved from GitHub to Bluesky argues that AI turns programming into trimming down oversized output, and that small teams of generalists will do it best.

## Credibility at a glance

**Medium.** It is an open and personal essay, but its productivity numbers are self-reported and differ from an earlier post by the same author, and one key audience figure misleads.

## Before and after

| Aspect | At GitHub | At Bluesky |
|---|---|---|
| Role | Software engineer in billing | Product engineer on an AI app |
| Team | About 30 engineers in billing | 3 people on the app Attie |
| Who writes the code | Largely by hand at first | AI writes 100% of it |
| Pull requests (proposed code changes) | 3 to 5 a week | About 20 a day |
| Code review | A coworker must approve | AI review, own review, a coworker only when needed |
| Working day | Predictable | Varied and exhausting |

## Main claims

- AI produces too much, so the work resembles shaping clay: the engineer removes what is not needed.
- The author ships about twenty pull requests a day, partly because no coworker has to approve each one.
- Large teams no longer make sense when engineers build with AI.
- Generalists will outnumber specialists, although experts stay valuable for spotting risks quickly.
- AT Protocol, the open technology under Bluesky, suits AI agents because users own their data in a structured form.
- This way of working is exhausting, and the author admits that betting on being a generalist could be wrong.

## What follows from it

The author advises engineers to learn a second field, such as product, infrastructure or marketing. Teams should rely on trust, automatic review and fast fixes instead of mandatory approval. The essay also warns that divided attention is dangerous in safety-critical work.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| From 3 to 5 pull requests a week to 20 a day | Unconfirmed | Not found |
| An instant audience of 45 million potential users | Misleading | [TechCrunch, August 2026](https://techcrunch.com/2026/08/11/blueskys-active-user-base-is-shrinking-as-its-focus-expands-beyond-the-app/) |
| Shorter context often improves AI results | Confirmed | [Chroma's experiments](https://research.trychroma.com/context-rot) |
| Social media algorithms promote anger | Partly | [Study in PNAS Nexus](https://academic.oup.com/pnasnexus/article/4/3/pgaf062/8052060) |
| Large teams no longer make sense | Opinion | Not applicable |

**Pull requests.** In [the author's post from July](https://brittany-ellich.offprint.app/a/3mrjj34puva23-108-prs-in-eight-days-accidentally-discovering-loop-engineering) the earlier average was 5 to 10 a week, not 3 to 5. The same post reports 108 tasks in eight days, which is about 13 or 14 a day. It also says that only about two changes a day reached production. The essay does note that the pull requests became smaller, so their number does not measure value.

**Audience.** The figure of 45 million matches registered accounts. TechCrunch quotes an outside estimate of 10.4 million monthly users of the mobile app in June 2026. That was 27% fewer than a year earlier.

**Anger.** The study examined only Twitter. It supports the claim for that platform, not for social media in general.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [Study in PNAS Nexus](https://academic.oup.com/pnasnexus/article/4/3/pgaf062/8052060) | Primary research | Partly, because it covers one platform |
| [Agent identity specification](https://ident.link/) | Bluesky's own document | Yes, but it is still a draft |
| [AT Protocol spaces announcement](https://atproto.com/blog/atproto-spaces-alpha) | Announcement by the project | Yes, with a warning against production use |
| [Context rot report](https://research.trychroma.com/context-rot) | Vendor research | Yes |
| [Cory Doctorow's speech](https://doctorow.medium.com/https-pluralistic-net-2025-12-05-pop-that-bubble-u-washington-8b6b75abc28e) | Commentary | Yes, the metaphor is reported correctly |

I opened 7 of about 17 substantive sources, leaving out home pages and product pages. Doctorow goes further than the essay suggests. The speech argues that many AI tools are funded precisely to turn people into helpers of machines. Private data in AT Protocol is an early test version, and its authors say that breaking changes will come.

## The author and their interest

**Fact:** Brittany Ellich works for Bluesky on Attie, and the essay says so. **Fact:** The essay invites developers to build on AT Protocol, which that employer created. **Fact:** The essay was written for a [contest with a grand prize of $10,000](https://blog.pragmaticengineer.com/how-software-engineering-is-changing-an-essay-challenge/), and its first line mentions the contest. **Fact:** The essay does not mention that [many Bluesky users blocked Attie](https://techcrunch.com/2026/03/30/blueskys-new-ai-tool-attie-is-already-the-most-blocked-account-other-than-j-d-vance/) soon after its launch. I found no sign of a hidden or sponsored interest.

## Critique

The strongest part is the balance: the author is enthusiastic about AI, yet describes the fatigue, the cost and personal doubts. The weakest point is the use of pull request counts as proof of speed, because the baseline changes between the two posts. The most important omission is quality, since the author expects more bugs but gives no figures for bugs or outages. The best counterargument comes from the essay itself: Bluesky doubled from about 25 to 50 people in the year when large teams supposedly stopped making sense. Rely on the essay as an honest picture of daily work in a tiny team, but check the audience figures and the review-free process yourself before copying them.

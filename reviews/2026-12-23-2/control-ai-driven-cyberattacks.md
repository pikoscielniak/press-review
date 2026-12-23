## In one sentence

Companies should answer AI-driven cyberattacks with seven layers of protection, in which AI detects threats but a separate set of rules decides what may happen.

## Credibility at a glance

**Medium.** The main advice agrees with recognized security guidance, but the article links to no sources and offers no evidence that its own platform or six-month plan works.

## How the proposed platform decides

The key idea is the separation of detection from permission. Zero Trust means that no user, device or program is trusted just because it is inside the company network.

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[Data from devices, networks and user accounts] --> B[AI looks for unusual behavior and scores the risk]
    B --> C{"Separate policy layer: is the action allowed?"}
    C -->|yes| D[End the session or isolate the device]
    C -->|high risk| E[A person decides]
    D --> F[Permanent record for audit]
    E --> F
```

## Main claims

- AI helps attackers with convincing phishing, faked voices and videos, faster attacks and malware that changes its behavior.
- Fighting AI with AI is not enough. Protection needs several layers and human oversight.
- Every AI agent, meaning a program that acts on its own, should have its own identity, minimal permissions and short-lived credentials.
- Agents should run in isolation, with read-only access by default and human approval for risky actions.
- Text from outside should be treated as untrusted, because it can hide instructions for the model. This attack is called prompt injection.
- A company can introduce the whole platform in four phases over six months.

## What follows from it

The author addresses companies, especially banks. The article advises them to measure how fast they detect and stop attacks, not only how accurate detection is. It also proposes a research topic: recognizing a hijacked agent by its behavior and limiting its permissions before it does damage.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| AI makes phishing convincing | Confirmed | [Study with 101 participants](https://arxiv.org/abs/2412.00586) |
| Prompt injection and excessive permissions are major risks | Confirmed | [Cloud Security Alliance on the OWASP list](https://cloudsecurityalliance.org/blog/2026/10/21/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters) |
| A separate layer should authorize actions | Confirmed | [The same analysis](https://cloudsecurityalliance.org/blog/2026/10/21/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters) |
| Unusual behavior reveals a hijacked agent | Partly | [Google's test of its own detector](https://developers.googleblog.com/en/how-agent-anomaly-detection-scores-on-benchmarks-we-didnt-write/) |
| The platform can be introduced in six months | Unconfirmed | Not found |

**Phishing.** In the study, 54% of people clicked links in messages written entirely by AI. Messages from human experts had the same result, and ordinary phishing reached 12%. The sample was small.

**Behavior.** Google's detector flagged 87% of the harmful instructions that agents carried out in tests. It caught only 4 of 18 cases that used planted memory. It also raised false alarms in 2% to 16% of harmless sessions, depending on the test. These are the vendor's own results in simulated applications.

**Six months.** The author gives no example of a company that did this. A survey [cited by ManageEngine](https://www.manageengine.com/insights/it-security/zero-trust-maturity-model) suggests that mature Zero Trust alone usually takes much longer. In it, 43% of respondents needed five to seven years and 28% needed more. A first version limited to a few systems could be faster.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| OWASP, a community that publishes security guidance | Guidance, named without a link | Yes, according to the analysis above |
| Zero Trust Architecture | Standard, named without a link | Yes, the [abstract of the NIST standard](https://csrc.nist.gov/pubs/sp/800/207/final) agrees |
| NIST AI Risk Management Framework | Guidance, named without a link | Not checked |
| CISA, the US cybersecurity agency | Guidance, no document named | Could not be checked |

The article contains no links to sources, so there was none to open. I found the Zero Trust standard myself and read only its abstract. Two places in the text contain leftover source labels, such as the name of an OWASP project followed by "+1", with nothing behind them. The reader therefore cannot tell which document supports which statement.

## The author and their interest

**Fact:** Akhil Kumar Gupta's [Medium profile](https://medium.com/@akkhil0024) also lists articles on designing AI agent platforms for large companies. The article links a LinkedIn profile, but I could not confirm the author’s employer or experience. **Fact:** The text recommends no specific commercial product. **Circumstantial:** The proposed platform and research topic are the author’s own ideas, which gives a natural interest in presenting them as new. I found no sign of sponsorship or of a product for sale.

## Critique

The strongest part is the principle that AI may detect a threat but independent rules must authorize the response. The weakest point is the six-month plan, which has no costs, team size or example behind it. The most important omission is the price of mistakes, because automatic blocking in a bank can also lock out honest customers and employees. The best counterargument is that agent identity is less of an open field than the article suggests. In February 2026 [NIST proposed a project](https://www.nist.gov/news-events/news/2026/02/new-concept-paper-identity-and-authority-software-agents) that would apply existing identity standards to agents. Rely on the article as a checklist of protections, but take the details from the original standards and set your own schedule.

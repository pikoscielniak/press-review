## In one sentence

Because AI has made writing code cheap, every engineer now needs the main skill of a staff engineer, which is deciding what is worth building.

## Credibility at a glance

**Opinion.** This is career advice drawn from the author's own experience, and it offers no data for its few claims that could be checked.

## What changes for an engineer

A staff engineer is a senior specialist who influences several people or teams without being their manager. The author borrows three duties from military staff officers.

| Duty | Before | Now, for everyone |
|---|---|---|
| Planning | You wait for a well-described task | You help decide what the tasks should be |
| Logistics | You estimate how long the code will take | You keep asking whether the feature is worth continuing |
| Coordination | You are judged by your own code | You explain the purpose before agents start, so the team decides better |

## Main claims

- Many talented engineers become senior within two years and then stay there, because the next step is poorly described.
- AI agents are good at the clearly described tasks that used to go to junior and mid-level engineers.
- A prototype can now reach production in an hour. The new risk is moving fast in the wrong direction and keeping bad features alive.
- Code review now checks whether a feature serves the business goal, not whether the code has small flaws.
- Claude writes better code than an engineer with ten years of experience, but it lacks taste and judgement.
- The new duties come without a pay rise, and some people will miss the craft of writing code.

## What follows from it

The author advises engineers to start with small habits. Before each meeting, spend five minutes writing down what the group must learn or decide. Write often, explain why a feature matters before agents build it, and regularly check whether it should continue. The article says that these skills can be learned without ten years of experience.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| Writing code is no longer the bottleneck | Partly | [Harvard study](https://fion.ac/jellyfish.pdf) |
| Reviews now check goals instead of code details | Unconfirmed | Not found |
| Claude writes better code than an engineer with ten years of experience | Unconfirmed | Not found |
| Staff engineers are not measured by their code | Partly | [Will Larson's description of the role](https://lethain.com/staff-engineer-archetypes/) |
| Everyone now needs the skills of a staff engineer | Opinion | Not applicable |

**The bottleneck.** The study covers 655 companies. After they adopted AI agents, the amount of code grew by 44%, while resolved tasks grew by only 13.7%. The study names code review as the bottleneck. It does not show that choosing the right features is the main limit.

**Reviews.** The same study found that code now spends longer in review and gets more requests for changes. This does not suggest that checking the code itself has become unimportant.

**Better code.** I found no direct comparison with engineers of ten years' experience. One [study of 37,623 code changes](https://arxiv.org/abs/2609.17598) found that quality differs strongly between AI tools. Some did better than people on certain measures and some did worse. Its data ends in July 2025, so it says little about today's models.

**The role.** Larson describes four types of staff engineer. Some write less code over time, but one type exists to solve deep technical problems. The author describes only part of the role.

## The article's sources

| Source | Type | Does it support the author |
|---|---|---|
| [Post about improvements to Medium's editor](https://medium.com/medium-eng/what-we-built-for-medium-editors-this-year-and-what-i-broke-1213c2746703) | Post on Medium's own engineering blog | Could not be checked |

I opened 0 of the 1 linked source, because the page refused automated access. The article gives no source for its statements about AI or about the origin of the job title. A military staff does [plan and coordinate for a commander](https://en.wikipedia.org/wiki/Staff_(military)), as the author says. I found no source that confirms that the engineering title comes from there.

## The author and their interest

**Fact:** Scott Batson is a staff engineer at Medium, the platform that hosts this article, according to Batson’s [professional page](https://sbatson5.github.io/). The article mentions this work. One of the two profile notes under the article says principal engineer. **Fact:** The same page lists earlier roles as a lead engineer at Netflix Studios, an engineering manager and a head of engineering. This fits the experience in the article. **Fact:** Batson gave a [talk with the same message](https://gitnation.com/events/react-day-berlin-2026/talks) at React Day Berlin 2026, and the article says so. **Circumstantial:** The article promotes the skills that the author’s own career is built on. I found no product for sale in the text and no sign of sponsorship.

## Critique

The strongest part is the practical advice, because five minutes of preparation or a short explanation costs little and can be tried tomorrow. The weakest point is the confident statement that AI writes better code than an experienced engineer, which has no evidence behind it. The most important omission is how junior engineers will gain judgement if agents take over the tasks on which people used to learn. The best counterargument is that not everyone can decide what to build, because a team also needs people who understand and check the code. Rely on the article for its habits of planning and communication. Check its claims about AI and code review against data from your own team.

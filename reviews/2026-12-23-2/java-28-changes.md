## In one sentence

Java 28 brings 12 changes that question some of Java's oldest design decisions, but several are still experimental, so developers should test before they adopt.

## Credibility at a glance

**High.** Every fact I checked matches independent reports or the Java source code, although the article links to no sources and leaves out several switches that readers must turn on.

## What is ready and what is not

A preview feature is complete but may still change, and developers must switch it on. An incubator feature is an earlier experiment. A garbage collector is the part of Java that frees unused memory. ZGC and Shenandoah are two of them.

| Change | State in Java 28 |
|---|---|
| Value objects, which have no identity of their own | Preview |
| Strict field initialization | Preview |
| Lazy constants | Fourth preview |
| Simple JSON API | Incubator |
| Vector API | Thirteenth incubator |
| Structured concurrency | Final |
| API for cryptographic keys in PEM text format | Final |
| Storing compiled code between runs | Final |
| Faster start of ZGC | Final |
| Self-adjusting memory size in ZGC | Final, off by default |
| Generational mode in Shenandoah | Default for Shenandoah |
| Java for Intel Macs | Marked for later removal |

## Main claims

- Value objects are the biggest change. Two of them with the same content count as equal under the `==` operator.
- A built-in JSON API makes an external library unnecessary for simple reading. It does not replace Jackson.
- Structured concurrency is final after seven previews. It treats related parallel tasks as one unit, so one failure cancels the rest by default.
- Java can store compiled machine code and reuse it at the next start. This shortens startup without rewriting the application.
- Two changes help ZGC start faster and choose its own memory size.
- Java 28 has no long-term support, and several features are unfinished.

## What follows from it

The author advises teams to stay on Java 25, which has long-term support, unless a new feature solves a real problem. The article recommends experiments and measurements before adoption. Teams that build on Intel Macs should start planning a move.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| 12 changes, feature freeze in December, release in March 2027 | Confirmed | [InfoQ roundup](https://www.infoq.com/news/2026/12/java-news-roundup-nov30-2026/) |
| Equal value objects are equal under `==`, with no promise of speed | Confirmed | [InfoQ on value objects](https://infoq.com/news/2026/08/jep401-value-objects-preview) |
| Simple JSON can be read without a library | Confirmed | [Java source code](https://raw.githubusercontent.com/openjdk/jdk/master/src/jdk.incubator.json/share/classes/jdk/incubator/json/JsonValue.java) |
| Structured concurrency is final after seven previews | Confirmed | [InfoQ roundup](https://www.infoq.com/news/2026/10/java-news-roundup-oct12-2026/) |
| Stored compiled code speeds up startup without a rewrite | Partly | [VirtusLab test](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/) |

**Stored compiled code.** No code changes are needed, but the article does not mention the preparation. The application must first complete a training run that creates the cache. Training and production must use the same garbage collector and the same processor features. In VirtusLab's small test, startup was about 47% shorter with stored code and 38% shorter without it, on four virtual processors. On one virtual processor the figures were 51% and 13%.

**Missing switches.** Value objects need the `--enable-preview` option. The JSON example needs [an extra option](https://infoq.com/news/2026/08/java-native-json-api) for applications on the class path. The headline startup gains of ZGC [depend on the self-adjusting memory setting](https://infoq.com/news/2026/11/jep-545-jdk-28), which is off by default. The article calls that setting optional but does not connect the two.

## The article's sources

The article gives no sources. Its only links lead to the author's profile and to a free copy of the same text. It names the number of each Java enhancement proposal, so readers can find the originals themselves. The official proposal pages refused my automated access, so I relied on InfoQ, VirtusLab and the public Java source code.

## The author and their interest

**Fact:** The author signs only as Harry. The note under [the article](https://medium.com/javarevisited/i-didnt-expect-java-28-to-change-this-much-afad110a6707) describes a Java developer who loves to write. I could not confirm the author's full name, employer or experience. **Fact:** The text is for Medium members, but the author links to a free version. It advertises no product or course. I found no sign of a hidden interest in these claims.

## Critique

The strongest part is the clear split between finished and experimental features, with a sensible warning in almost every section. The weakest point is the lack of any link or measurement, so the reader must take each statement on trust. The most important omission is the practical cost: the training run, the extra options and the settings that are off by default. The best counterargument to the enthusiastic title is that the two most striking changes, value objects and JSON, are not finished. Rely on the article as an accurate overview of Java 28, but check the setup steps and measure the speed yourself.

## In one sentence

Seven common habits make .NET application logs hard to search and costly to run, and each has a simple fix that keeps log values as separate, searchable fields.

## Credibility at a glance

**Medium.** Most of the advice matches the official documentation, but the article cites nothing, and two of its examples do not work together without a setting it never mentions.

## Seven habits and their fixes

A structured log stores values such as an order number as named fields, not only as part of a sentence.

| Old habit | Suggested fix |
|---|---|
| Building the message with string interpolation | A fixed message with named placeholders |
| Logging only the text of an error | Passing the whole exception to the logger |
| Marking everything as "Information" | Giving each level a clear meaning |
| No link between lines of one request | Shared fields (scopes) and trace identifiers |
| Ordinary logging calls in very busy code | Logging methods generated at compile time |
| Logging passwords and personal data | Logging identifiers and hiding the rest |
| Plain text in production | Structured JSON output |

## Main claims

- String interpolation inserts values into the text before the logger sees them. The logger can then no longer store them as fields.
- Logging only the message of an exception loses its type, its inner exceptions and the stack trace, which shows where it happened.
- Scopes add the same fields, such as an order number, to every line inside them. OpenTelemetry, an open standard for monitoring data, adds trace identifiers.
- The `LoggerMessage` source generator removes the cost of templates and boxing, which is wrapping simple values in objects. It also checks messages at compile time.
- Searching the code for three patterns takes a minute, and fixing them removes most of the trouble.

## What follows from it

The author advises .NET developers to start with a quick search of their own project. They should look for interpolated messages, logged `ex.Message` values and empty `catch` blocks. The choice of library matters less than keeping values as fields.

## Do the claims hold up

| Claim | Verdict | Independent source |
|---|---|---|
| Interpolation loses the link between names and values | Confirmed | [Microsoft rule CA2254](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2254) |
| Generated logging methods are faster and checked at compile time | Confirmed | [Microsoft on source generation](https://learn.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator) |
| OpenTelemetry adds trace identifiers to logs | Confirmed | [OpenTelemetry documentation](https://opentelemetry.io/docs/languages/dotnet/logs/correlation/) |
| With scopes, every line carries the shared fields | Partly | [Microsoft on logging](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/overview) |
| Passwords, tokens and card data do not belong in logs | Confirmed | [OWASP cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) |

**Scopes.** The console output shows scopes only when the `IncludeScopes` setting is on. In the [.NET source code](https://raw.githubusercontent.com/dotnet/runtime/main/src/libraries/Microsoft.Extensions.Logging.Console/src/ConsoleFormatterOptions.cs) this setting has no starting value, so it is off. The article's JSON example does not turn it on. A reader who copies both examples will therefore not see the order and customer fields from the scope.

**Trace identifiers.** They appear only on lines written while a traced operation is active. In ASP.NET Core this covers lines written during a request.

**Personal data.** OWASP, a non-profit that publishes security guidance, does not ban e-mail addresses outright. It lists them as data that needs special treatment.

**The one-minute search.** The claim that three fixes remove most of the trouble is an opinion. The suggested patterns also cover only two logging levels, so interpolated warnings would be missed. Rule CA2254 finds such messages at every level, but by default it appears only as a suggestion.

## The article's sources

The article gives no sources. Its only links lead to the author's profile. I compared its advice with documentation from Microsoft, OpenTelemetry and OWASP.

## The author and their interest

**Fact:** The note under [the article](https://blog.devops.dev/logging-in-net-stop-logging-like-its-2015-335eb282585c) presents Bharat Chandera as an experienced .NET and Angular developer. I could not confirm the author's employer. **Fact:** The article mentions Seq, Elastic, Application Insights and Serilog, but it recommends none of them over the others. It links to no product, course or newsletter. I found no sign of a hidden interest.

## Critique

The strongest part is the format: each habit is short, concrete and paired with a fix that can be applied the same day. The weakest point is the scope example, which gives no visible result with the JSON setup shown later. The most important omission is automation, because the built-in rule CA2254 and Microsoft's own [tools for hiding sensitive data](https://learn.microsoft.com/en-us/dotnet/core/extensions/logger-message-generator) go unmentioned. The best counterargument is that small applications read only by people may not need structured logs, and Microsoft itself allows switching the rule off in that case. Rely on the article as a checklist, but verify the scope settings and test what your log platform really stores.

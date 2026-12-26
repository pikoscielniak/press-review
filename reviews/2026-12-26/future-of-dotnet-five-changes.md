## In one sentence

Five parallel changes in Microsoft's .NET ecosystem are shifting developers' work from writing code towards modelling, measuring, connecting and checking it.

## The five changes

| Change | What it gives you |
|---|---|
| C# 15 types | Invalid states are harder to write |
| Newer runtime | Speed without code changes |
| Aspire | One model of a distributed app |
| Agent Framework | AI that performs actions |
| Better tooling | Faster work in large solutions |

## Summary

Bharat Chandera argues that these changes belong together. The first is about business rules. A payment described by loose fields can be "successful" and still carry an error message. If each outcome is a separate type, such combinations cannot be written. C# 15 extends this with union types and closed hierarchies, which tell the compiler all permitted options.

The second is performance. Improvements in the runtime can speed up an application without rewriting it. They will not fix slow database queries, so measure first.

The third is Aspire, which describes services and their dependencies in code. It helps with local development and monitoring, and it does not replace Kubernetes. The fourth is AI agents. An agent may suggest a refund, but ordinary code must check permissions, limits and duplicates. The fifth is tooling. AI writes code faster, so the skill of reviewing it gains value.

The author ends with a plan for the coming year:

- **Upgrade:** .NET 8 and .NET 9 lose support in November 2026. Evaluate .NET 10, which has long-term support.
- **Explore C# 15:** look for business rules that stronger types would simplify.
- **Try Aspire:** use one existing multi-service application and judge the results.
- **Start small with agents:** keep authorisation and audit in backend services, and add human approval where the risk requires it.
- **Find real bottlenecks:** do not adopt tools just because they exist.
- **Caveat:** these are starting points, not mandatory migrations.

## Credibility

**High.** The described features exist, and the advice is cautious. The article was written before .NET 11 was released on November 10, so its remarks about previews are out of date.

- It says support for .NET 8 and .NET 9 ends on November 11, 2026. Microsoft's date is [November 10](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

## Author's interest

**None found.** The author is a .NET and Angular developer. The article sells nothing and mentions only Microsoft's documentation, with no sign of sponsorship.

## Critique

The article repeats Microsoft's direction without any drawbacks, measurements or alternatives, such as plain containers instead of Aspire. The best counterargument is that nothing here is urgent except the end of support, and a team that upgrades its runtime and ignores the other four changes loses little in 2027.

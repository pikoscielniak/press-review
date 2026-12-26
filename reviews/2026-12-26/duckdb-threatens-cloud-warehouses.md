## In one sentence

A new extension lets DuckDB run one query across many machines, so companies may no longer need to move to a second data engine as they grow.

## How a query runs

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[Query reaches the coordinator] --> B[Runs on one machine at once]
    A --> C[A few seconds later: split into tasks for workers]
    C --> D[Workers exchange results through files in object storage]
    B --> E[The first to finish wins]
    D --> E
```

## Summary

DuckDB is a database engine known for fast analysis on a single machine. On December 1, 2026, its creators introduced DuckDB Scales, which spreads a query over many machines. Their reason is that the few queries touching huge amounts of data often bring the most value, and users had to run them elsewhere.

The data stays in object storage such as Amazon S3. A coordinator divides the query into stages and tasks. Each worker is an ordinary DuckDB process that receives a piece of SQL and plans it locally. Workers pass results through files, so a failed task can simply be repeated.

Vu Trinh thinks the main benefit is not scale but continuity. A company usually starts small, outgrows DuckDB, runs two engines for a while and then migrates everything. With the extension it could keep the same engine and SQL, and only add servers.

- **Two runs at once:** each query starts on one machine, and the distributed version follows a few seconds later. Small queries avoid the extra cost.
- **Partial totals:** workers first add up their own data and exchange only the summaries. Spark does the same.
- **Availability:** it exists only as a preview in Amazon Athena. An open-source release is planned for the first half of 2027.
- **Author's caveat:** it is not yet a full replacement for BigQuery or Snowflake.
- **Prediction:** Amazon, which bought the company behind DuckDB, may build a full platform around it and retire Redshift.

## Credibility

**High.** The technical description matches [the creators' own announcement](https://ducklabs.com/news/2026/12/01/duckdb-scales). The "threat" in the title is an opinion, and the author apologises for the drama. The only cited source is the maker of the product, and no independent test is mentioned.

## Author's interest

**Yes, disclosed.** The author earns from the paywalled article and points to their newsletter, and says both openly. We found no link to Amazon or DuckLabs.

## Critique

The article does not mention that Amazon bought the company but [not the open-source project](https://www.aboutamazon.com/news/company-news/aws-ducklabs), which stays with an independent foundation. The best counterargument is that companies choose Snowflake or BigQuery largely for access control, governance and having no servers to manage, which a faster engine alone does not replace.

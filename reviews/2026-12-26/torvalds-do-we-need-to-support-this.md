## In one sentence

Before fixing or adding unusual behaviour, engineers should ask whether the system needs to support it at all, because every exception becomes someone else's long-term burden.

## Summary

The article starts from a dispute on the Linux kernel mailing list on December 11. Linus Torvalds accepted fixes for listing files with extremely long names, but doubted that Linux should allow such names. They proposed a system-wide limit of 1 KB for a single file or directory name. Kernel developer Bernd Schubert objected with a real case. Their former employer, DDN, had to turn Amazon S3 object names into file names, and escaping special characters can triple a 1,024-byte name.

The author uses this to describe a common pattern. Someone finds a problem with an odd behaviour, an engineer fixes it, and the next one fixes another problem. Each patch is correct, yet nobody questions the original decision. The team that approves an exception gets the benefit. The teams that maintain the system later pay for it in testing, database changes and API contracts.

The author does not conclude that unusual needs should be refused. The better question is where the complexity should live: in the shared platform, or in the one integration that needs it.

- Most Linux filesystems limit names to 255 bytes, but the kernel's common file layer does not generally enforce this.
- The 1 KB limit leaves room for Windows names, which can grow when converted to UTF-8.
- Schubert tested long names without failures, but admitted that their own earlier limit could have been stricter.
- A feature that works in one layer may still break backup tools, file managers or older clients.
- The limit is still only a proposal.

## Credibility

**High.** The account of the kernel discussion agrees with [independent coverage](https://fosswire.org/news/torvalds-proposes-1kb-vfs-path-component-limit-after-fuse-lo), although the article does not link to the thread. The enterprise application in the middle is an invented illustration, not evidence.

## Author's interest

**None found.** The article promotes no product, course or newsletter, and we found no link between the author and the companies mentioned.

## Critique

The article offers no way to decide in practice, such as counting affected users or estimating the maintenance cost of an exception. The best counterargument is that a late limit also breaks things: once a paying customer depends on long names, removing them moves the cost to that customer rather than eliminating it.

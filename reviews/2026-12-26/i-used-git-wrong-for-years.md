## In one sentence

Being good at Git means understanding the state of your repository and the history you want to leave, not knowing more commands.

## Which command undoes what

| Goal | Command | Changes history? |
|---|---|---|
| Undo a local commit | `git reset --soft HEAD~1` | Yes |
| Undo a shared commit | `git revert <commit>` | Only adds to it |
| Find a lost commit | `git reflog` | No |

## Summary

For years Rupal Singhal used Git as a save button. They ran `git add .`, wrote messages such as "final fix", and used `git reset --hard` when something broke. Senior colleagues treated Git as a system for managing change. History is part of the product, because someone will need to understand it months later.

Most of the advice follows from one distinction. Your local history can be messy, and you may rewrite it freely before sharing. Shared history needs care, because other people's work depends on it. So the author suggests cleaning up local commits with `git rebase -i`, and undoing shared ones with `git revert`.

- **Commits:** each should be one meaningful change with a message that says what and why.
- **Staging:** choose files deliberately, or use `git add -p` to pick parts of a file. This keeps out secrets and debug logs.
- **Merge or rebase:** neither is always better. Decide what history the team wants to preserve.
- **Branches and pull requests:** keep them small and explain the reason and the tests.
- **Updating:** run `git fetch` and look at the changes before you integrate them.
- **Investigating:** use `git blame`, `git log --grep` and `git bisect`, which finds the faulty commit by binary search.
- **Protection:** enforce rules on the main branch instead of relying on discipline.
- **Warning:** a clean, linear history is not automatically a useful one.

## Credibility

**High.** The advice agrees with Git's documentation. The article mentions Git and GitHub guidance but links to neither, so readers must find it themselves.

## Author's interest

**Yes, disclosed.** The article closes with an offer to build products for clients. This has no bearing on the Git advice, which promotes no tool or course.

## Critique

The section on `git reflog` leaves out its limits: it cannot bring back changes you never committed, and entries for unreachable commits [expire after 30 days by default](https://git-scm.com/docs/git-gc). The best counterargument is that a team that squashes every pull request into one commit gets a readable history anyway, so polishing local commits may be wasted effort there.

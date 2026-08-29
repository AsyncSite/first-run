# First Run

**A project's getting-started guide is true on the author's machine and nowhere else.**

Nobody runs the README in CI. It is prose, so it rots quietly: a port that was
free last year is taken now, a Docker release stops honouring a field the
compose file relies on, a packaged resource is dropped from a wheel and one
command starts crashing. Maintainers do not see it, because their machine still
works. The newcomer sees it, spends a day on it, and usually leaves without
telling anyone.

First Run is an agent that treats the getting-started guide as something to
execute rather than to read. It follows the documented steps in a disposable
environment, watches what actually happens, diagnoses the failures, and opens a
pull request upstream with the fix.

## Why this exists

We followed one project's quickstart exactly and it did not come up. Three
separate causes, none of them mentioned in the documentation:

| What the docs said | What actually happened |
|---|---|
| `datahub docker quickstart` | GMS died waiting on `search:9200` — the compose file declares `hostname: search`, and Docker 29 no longer publishes that as a network alias |
| Use port 8080 | Already taken by an unrelated container, and the failure surfaced as a container with no network rather than a port conflict |
| `datahub datapack --help` | `FileNotFoundError` — the published wheel is missing a resource file the command reads |

The last one became [datahub-project/datahub#19011](https://github.com/datahub-project/datahub/pull/19011),
a one-line packaging fix. Finding it took an afternoon. Nothing about that
afternoon required a human.

## What the agent does

```
read the guide  ->  run it in a clean container  ->  observe the real failure
      ->  diagnose  ->  patch  ->  verify the patch fixes it  ->  open a PR
```

Every step is recorded in an append-only ledger, and every claim the agent makes
about a failure has to point at output that actually occurred. A diagnosis with
no observed evidence behind it is discarded rather than filed: a maintainer's
attention is the scarcest thing in this loop, and a confident wrong issue costs
more than silence.

## Status

Early. Built in the open for the
[All Things Agentic Hackathon](https://allthingsagentichackathon.devpost.com/).

## Licence

Apache 2.0.

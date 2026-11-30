# Suspector: limits and what we got wrong

Where Suspector stops, what the demo does not prove, and the mistakes earlier versions of our own text and app made.
Numbers here come from `facts.json` in the project (written by a script from the code) or from the demo site, dated.

## 0. What our own documents got wrong, and the fix

| Was | Found by | Now |
|---|---|---|
| The MCP section implied a CI pipeline could call the tools unattended. Forge MCP tools need a one-time OAuth sign-in. | our own check of the auth flow, 2026-11-27 | "a coding agent signed in with OAuth"; no unattended CI claim |
| A release check could say READY for a fix version whose work items trace to nothing. | review round 3, 2026-11-25 | such a version is not READY and says why |
| The Confluence snapshot left out the changes Teamwork Graph found, so the record disagreed with the dashboard. | review round 1, 2026-11-25 | the snapshot lists them |
| The gap for a hazard above the acceptable band read "Risk is not acceptable" for a review-band risk. | review, 2026-11-27 | "Risk is above the acceptable band (review: reduce it or justify it)" |
| Change impact ignored requirements linked straight to a hazard. | importing the Open PCA requirements, which we did not write | fixed, with a test |

## 1. Known limits

- Traceability only: Suspector does not certify compliance and replaces no quality reviewer or signature.
- "Changed after the test passed" is judged by time and, for AI models, by the recorded model version. A test run on a
  feature branch before the merge stays suspect until it is re-recorded or reviewed.
- Teamwork Graph has no merge time: a pull request's change time is the last-update time Suspector first read for it.
- A pull request counts on the Jira work item it names, whatever files it changed; a docs-only pull request that names
  a traced item re-opens its tests (a reviewer clears it with "No re-test needed" and a rationale).
- Risk acceptability uses one fixed matrix (severity x probability: up to 4 acceptable, 5 to 9 review, 10 and over
  unacceptable), not the criteria of the manufacturer's own risk management plan (ISO 14971 §4.4).
- Test results are recorded in Suspector (work item panel, Rovo agent or MCP tools), not imported from a
  test-management tool.
- Open Bugs are listed as known residual anomalies (IEC 62304 §5.8.2); Suspector cannot tell whether each was evaluated
  (§5.8.3).
- One Jira project per analysis; up to 2,000 traced issues per load; development activity for up to 100 traced items
  and 25 artifacts per item; up to 100 open Bugs per release check. Suspector says when a limit applied.
- Teamwork Graph is a Preview API, and on large projects it can rate-limit a second read within about a minute (seen on
  a 798-issue test project), or refuse reads for a few minutes ("not permitted to query this organization", seen on
  the demo site 2026-11-26 to 28). Suspector then uses each item's last good reading and says so; a release check withholds READY when such an item is in the release's scope or can re-open a test in it. The last reading keeps no titles, so those changes show without one.
- Forge MCP tools need a one-time OAuth sign-in per client; no unattended pipeline.
- Results, risk estimates and model versions live in the work item's `traceguard` property. Anyone who may edit the
  work item can also change that property through Jira's REST API, without Suspector's audit comment: the comments are
  the record of what Suspector wrote, not a tamper-evident log.

## 2. What the demo does not prove

- LungScout CT is a fictional project with synthetic data that we wrote. It shows the mechanics, not that a real team's
  trace is complete.
- The Open PCA test checks citations as written in a document we did not author; it judges no requirement's content.
- Teamwork Graph was tested with GitHub for Atlassian on one demo site and one repository. Bitbucket and GitLab reach
  Suspector through the same Teamwork Graph objects but were not tested.
- The judge path (install link, sample, steps) was run on an empty sandbox site with the app owner's own Atlassian
  account, not under a separate account.
- No medical-device team has used Suspector in its quality system yet. Before any such use, validate it for the
  intended use (ISO 13485:2016 clause 4.1.6).

## 3. Things we did not build

- Electronic signatures or 21 CFR Part 11 records: approvals stay in your existing quality system.
- Import from test-management tools (Xray, Zephyr): results are entered in Suspector.
- Analysis across several Jira projects at once.
- Automatic decisions on whether a model change is within a PCCP: Suspector asks, records the team's answer and its
  rationale, and never decides.

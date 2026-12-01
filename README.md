# non-dev-ai-skeptic-list

A curated list of X (Twitter) accounts that complain about AI usage **in software development** while not being software developers themselves. The blocklist equivalent of "BLOCKED" energy, minus the vibing coders.

Sparked by [this post](https://x.com/brainage19/status/2122988819222048802) (18 Nov 2026): "Someone should make a blocklist for non-software developers complaining about AI usage in software development." So we did.

## What qualifies an account

An account is listed only when **both** predicates hold, and every entry carries its evidence:

1. **Predicate A – complains about AI in a software-development context.** Not AI art. Not general AI doom. The complaint has to target AI-assisted or AI-generated *code* (vibe coding, Copilot-style tooling, AI code review, "AI is replacing software engineers", etc.).
2. **Predicate B – is not a software developer.** No evidence of writing software professionally or as a serious pursuit: no software/engineering job in bio or display name, no GitHub on X profile or personal site, no practitioner voice ("my PR", "our codebase"). Practitioners complaining about AI tooling are *excluded* – they have skin in the game.

Excluded by design: software engineers, CS students, founders who build, QA, data scientists, and anyone whose complaint is practitioner frustration rather than outsider sneering. Boundary classes (researchers, engineering managers, ex-devs) go to human review, not the list.

Every account in `blocklist.csv` has a matching line in `evidence.jsonl` with the post text, the bio at review time, and the verdict reasoning.

## Files

| File | What it is |
|---|---|
| `blocklist.csv` | `username,display_name,evidence_post` – one row per listed account |
| `usernames.txt` | One handle per line, same accounts as `blocklist.csv` |
| `ids.txt` | One X user ID per line. An ID never changes when a handle does. Accounts whose handle no longer resolves have no ID here |
| `evidence.jsonl` | Full decision record for every account reviewed, listed or not |
| `README.md` | This document: criteria, method, appeals |

## How to use it on X

X has no native block-list import. Block each account from its profile (`https://x.com/i/user/<ID>` opens the profile for an ID in `ids.txt`), or use a browser script or agent that does the same clicks, one block every few seconds.

X's automation rules say scripting the X website "may result in the permanent suspension of your account" ([X automation rules](https://help.x.com/en/rules-and-policies/x-automation)). X publishes no daily block limit ([X limits](https://help.x.com/en/rules-and-policies/x-limits)). Keep the pace slow and stop at the first rate-limit or warning screen.

## Appeals

Wrongly listed? Open a GitHub issue titled `appeal: @handle` with either:

- evidence you write software professionally (a GitHub, a company page, a repo), or
- the post we cited, in context, read as something other than a non-dev complaint.

Removals land in the next commit and in the changelog below. We would rather have an empty list than a wrong one.

## Method (short version)

Verdict values in `evidence.jsonl`: `listed` (on the list), `review` (awaiting the owner's call; used for boundary classes and for accounts whose post text needs thread context to show predicate A; carries a `reviewReason` saying what the owner is deciding), `dev-excluded` (developer evidence found), `not-candidate` (fails a predicate), `not-listed` (passed the predicates but the owner declined listing after review). `predicateA` records whether the post text alone carries predicate A. For a `review` record, false means the complaint needs thread context, which `reviewReason` names. A `not-candidate` record with false has no complaint about AI in software development in the text. A `listed` record with false was listed by the owner on thread context. `ownerVerdict` records the owner's decision, date and reason for every account he reviewed. `github` records the exact-username GitHub probe result, with corroboration notes when a match was found. `displayName` records the X display name when a GitHub match is corroborated by it.

1. Candidates come from reply/quote harvests around AI-in-dev posts and from logged-in X keyword searches (dev-context phrases: "vibe coding" + "technical debt", "AI slop" + "codebase", etc.). No paid API use.
2. Each candidate gets a pass-A check (is the complaint about AI *in software development*?) from the post text.
3. Pass-B checks for developer evidence: bio/display name regex, then bio links, then the linked website scraped for a GitHub, then exact-username GitHub probes. Any solid dev evidence excludes the account.
4. Remaining accounts get a human read. Nobody lands on the list from automation alone.
5. Every listed account gets a background check: a helper searches GitHub, GitLab, Codeberg, Modrinth, CurseForge, itch.io, Game Jolt, Steam, npm, PyPI and the bio's links for developer evidence, and reads the account's recent posts. It collects developer evidence only, nothing personal. A match on another site counts only when something links it back to the X account. `backgroundCheck` records the date, the helper's recommendation, the decision and a one-line summary.

Slang counts as naming AI coding: "cuck coding" and "cuckcoded" mean vibe coding. A non-developer who talks about it with authority meets predicate A.

The full run log for the pilot harvest (18-19 Nov 2026) is in `evidence.jsonl`.

## Changelog

- 2026-11-19: pilot. 1 listed, 4 in human review, 3 dev-excluded, 6 not-candidates.
- 2026-11-19: owner lead (Sh4de0 Frameless Portals thread). 2 listed (V2_Ultrakill_, _potatobag), 2 not-candidates (the mod author and a pro-AI reply). 3 listed total.
- 2026-11-20: owner verdict: 4 review accounts not listed (GuptaBioDD, ZidaneZ08902030, moonseesyou, GaryMarcus).
- 2026-11-20: harvest of two owner posts (read-the-code, luddite-fatigue) + meowajor lead. 11 listed, 7 review, 1 dev-excluded, 1 not-candidate. 14 listed total.
- 2026-11-20: diff-review corrections. 8 listed accounts downgraded (7 to review: post text needs thread context or shows a practitioner signal; 1 to not-candidate), 4 review accounts to not-candidate; postUrl added to every record; CSV rewritten with LF endings. 6 listed total.
- 2026-11-20: re-review corrections. taiping_rebel moved to review (same no-AI-in-text shape as the others); _potatobag predicate fields aligned; note cleanup. 5 listed total.
- 2026-11-20: third and fourth review rounds. predicateA aligned on seven review records; GitHub exact-username probes recorded for every account (nullDorito's corroborated match moved it to review); notes deduplicated; dash sweep. 4 listed total.
- 2026-11-20: fifth review round. nullDorito corroboration now cites in-record data (displayName field added). betizzel and volzhukbnyy GitHub matches annotated. predicateA sentence scoped. 4 listed total.
- 2026-11-20: sixth review round. predicateA doc wording corrected, nullDorito record deduplicated, displayName documented. 4 listed total.
- 2026-11-21: owner lead (Leave_MeBee thread, 53 posts). 0 listed. The OP is dev-excluded (her bio links her own game on Steam). 3 to review (TheslimeA, Fewixofficial, Anime_Dingo), 1 not-candidate. 4 listed total.
- 2026-11-21: owner verdicts on the review queue. 8 listed (nullDorito, KingPootPoot, blehipede, Dandy_Kaiju, QueenCodaDev, taiping_rebel, TFS_Rogue, TheslimeA), 2 not-listed (Zocklukas, vertexcubed_), 3 not-candidate (tamagochi_game, WackyMatthew91, Animencyclo). 12 listed total.
- 2026-11-22: owner verdicts. Fewixofficial and Anime_Dingo not listed. Review queue empty. 12 listed total.
- 2026-11-22: background checks on all 12 listed accounts. QueenCodaDev and taiping_rebel removed for developer evidence. 10 listed total.
- 2026-12-01: added `usernames.txt` and `ids.txt` (8 of 10 handles resolve to an ID; V2_Ultrakill_ and KingPootPoot return 404). Replaced the XActions instructions. 10 listed total.

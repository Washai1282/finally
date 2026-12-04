# Review of Changes Since Last Commit

Date: 2026-12-02. Base commit: `6b568a9`.

## Scope

One tracked file changed: `planning/PLAN.md`, which gained §13 "Review Notes: Questions, Clarifications & Simplifications" (28 numbered items and a list of simplifications). No existing sections were edited and there is no code in the change. `planning/REVIEW.md` (this file) is new.

## Findings in the new section

All four have been corrected in `PLAN.md`.

1. **Wrong section reference (item 7).** It attributed `.env.example` to §5 and §9. It is mentioned in §4.
2. **Self-contradicting simplification.** It said `docker compose up --build` could replace the compose file, which that command needs.
3. **Incomplete SSE advice (item 26).** Mapping red to `EventSource.CLOSED` alone would rarely show red, because a dropped connection stays in `CONNECTING` while retrying.
4. **A "simplification" that simplified nothing.** The P&L snapshot bullet kept the existing schedule and added pruning.

## Verification

- `git check-ignore --no-index` confirmed that `frontend/src/lib/` is ignored, and that `node_modules/`, `.next/`, `out/` and `db/finally.db` are not.
- No `.env` or `.env.example` appears in the project root listing.
- Not verified: Massive free-tier endpoints and rate limits (item 13), and strict Structured Outputs behavior with the chosen model (item 24).

## Remaining observations

- §13 is long and is loaded into every agent session through `CLAUDE.md`. Resolve the items and fold the decisions into §1–§12 soon, so agents do not treat open suggestions as requirements.
- Some simplifications (dropping `user_id`, deferring Massive, one start method) reverse decisions stated in the plan. They need the author's approval.
- The Stop hook in `.claude/settings.json` runs on every stop, and its prompt writes to the end of this file each time, so repeated reviews of the same diff may accumulate.

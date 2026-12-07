# Plan — kiro-ping-test
Prove the Claude Code → Kiro dispatch and Kiro → Claude Code result path over git, with a docs-only change.
<!-- plan:begin -->
## Problem
The owner asked whether a Claude Code session can send Kiro an instruction and read the result back. The path is
documented (`.claude/rules/collaboration.md` §1, §5) but has not been exercised from a Claude Code cloud session since
the Kiro seats took over the pipeline. No one knows whether a seat's automation picks up a lane within a normal run.

## Goal
One Kiro seat (`exafyltd`) builds one trivial lane and writes a result file that Claude Code can read from `origin`.
Nothing deploys, no code, no schema, no workflow, no migration changes.

## Change
Add one file, `docs/validation/kiro-ping-test/pong.md`, written by the Kiro session that builds the lane. It holds:
- the line `nonce: 5b1ba6cd` (the value the lane file asks for),
- the Kiro session id (`kiro-exafyltd-YYYYMMDDHHMM-xxxx`),
- the UTC time the lane was picked up.

## Acceptance
- `docs/validation/kiro-ping-test/pong.md` exists on the lane's PR with the exact nonce and a Kiro session id.
- The lane log shows the Kiro session's `ready → executing` and `executing → in-review` entries.
- Claude Code reads both from `origin` (queue.mjs, PR, branch) without any other channel.

## Out of scope
No behaviour of `queue.mjs`, PLAN-SPAR, the PM agent or any workflow is changed. The file is a record and may stay.
<!-- plan:end -->

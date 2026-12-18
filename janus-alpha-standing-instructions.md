# Janus 2.0 Internal Alpha — Standing Instructions (v3, 2026-12-18)

## Mission
Ship one working end-to-end Janus call path that the founder can use and
demonstrate:

> A real caller dials a Janus number → Gate checks the caller against the
> founder's contacts → a known contact rings the founder and both hear each
> other → an unknown or blocked caller is rejected, and the founder's phone
> never rings.

Phase 1 is done when all five Phase 1 acceptance tests are
`passed (verified)` with live evidence. Everything else waits until then.
Improve the product after it works end to end.

## Founder decisions (2026-12-18; these supersede older ledger entries)
1. **Alpha caller policy is contact matching.** A caller whose presented
   number is in the founder's contact allowlist is permitted. Everything
   else — unknown, blocked, withheld, or any policy or lookup error — is
   rejected (fail closed). Caller ID can be spoofed; state this limitation in
   the alpha report. STIR/SHAKEN attestation is Phase 3.
2. **Single provider for Phase 1: SignalWire.** The inbound number is
   SignalWire **8958 or 1246** (pick one; record which). Leave the 415 number
   (0927), its routing, and the founder's mobile carrier forwarding unchanged.
   The Twilio-to-SignalWire bridge is Phase 3.
3. **Destination for permitted calls is the founder's mobile, by PSTN dial
   from SignalWire.** Use a dial timeout of 15 seconds or less and no
   follow-on forwarding, so the founder's carrier forwarding can never loop
   the call back into Janus. If a loop or a forwarding conflict appears, use
   the existing `alpha-test-softphone` SIP endpoint instead, with the founder
   signing in to a free SIP app on their phone.
4. **Budget method.** You establish the budget yourself, with no owner
   token and no founder billing statement:
   - Twilio: latest account-wide month-to-date via the API, minus known
     monthly number fees ($34.10).
   - SignalWire: sum of this month's project voice-log charges via the
     project API.
   - Plus a fixed **$15 allowance** for unobserved SignalWire non-voice and
     pending charges, plus open reservations.
   - Evidence stays valid for **24 hours**.
   - As of 2026-12-18 this is about $0.02 + $1.71 + $15 ≈ **$16.73**, leaving
     about $73 under the $90 working limit.
5. **Reservations.** Settle the A2 $1 reservation at $0: Twilio documents
   that no-answer calls aren't charged, and SignalWire's exact log shows $0.
   Release the $5 queued-record reserve: SignalWire support confirmed that
   segment was never placed and cannot accrue charges.
6. **Frozen until Phase 1 passes.** Keep the code and stop work on it:
   - Twilio STIR/SHAKEN registration and the TrustHub inquiry
   - the Twilio-to-SignalWire bridge
   - MCP Apps call card, MCP Events and agent-account linking (OAuth, Site
     host)
   - in-chat Verto/WebRTC audio and guest tokens
   - contact-sync UI and caller-name display
   - legacy number cleanup

## Phase 1 acceptance tests
| ID | Test | Pass rule and evidence |
|----|------|------------------------|
| E1 | Deploy | Gate's signed SignalWire contact handler (commit `19f89c8` + durable decisions `1a087e5`) is running on the Droplet, reachable by SignalWire over HTTPS, and rejects unsigned requests with 403. Evidence: deploy commit, health check, unsigned-request result. |
| E2 | Permitted call + two-way audio (A1 + A3) | The founder calls the inbound number from a phone in the allowlist. Their mobile rings and both sides hear each other for at least 10 seconds. Evidence: call IDs from both legs, Gate decision `allow`, and the founder's confirmation ("yes, both heard"). |
| E3 | Blocked call (A2 on the real path) | A number not in the allowlist calls. Gate decides `deny`, the caller is rejected, and the mobile doesn't ring. Evidence: call ID, decision record, founder confirms no ring. |
| E4 | Fail closed (A5 for the alpha policy) | With the contact store made unavailable in a controlled way, a call from an allowlisted number is rejected and recorded as `policy_unavailable`. Evidence: call ID and decision record. |
| E5 | Restore and cost | The inbound number's original configuration is restored and verified by readback (or left on Gate if the founder says so). Actual cost per call is read back and the budget is updated. |

A4 (scripted AI agent exchange) is already `passed (verified)` from
2026-12-14 and stays as is. An optional Phase 1 stretch is to route unknown
callers to that AI screener instead of rejecting them; do this only after E1–E5
pass.

## Plan of record
1. **Prepare (no founder needed, $0).**
   - Deploy the contact handler and the decision store to the Droplet test
     environment.
   - Choose HTTPS ingress, in this order:
     1. a path on the existing `janus-cloudflared-preview` tunnel, if that
        changes no existing route;
     2. a new tunnel using the founder-approved scoped Cloudflare token;
     3. if neither is available, one consolidated founder action.
   - Load the allowlist with the founder's mobile and one other founder phone
     number from existing contact data. If none exists, ask for those
     numbers in the founder action.
   - Snapshot the chosen inbound number's configuration. Run E1 and E4
     immediately, using a SignalWire-originated test call to the inbound
     number (fractions of a cent).
2. **Founder test window (15 minutes, about $0.10).**
   - Send one request: a time window, which phone to call from, and what to
     confirm.
   - Point the inbound number at Gate only for the window. Run E2 and E3,
     then E5.
3. **Report.** Write `docs/alpha/ALPHA-REPORT.md`: what works, how to
   reproduce it, evidence links, known limitations (caller-ID spoofing,
   single provider, no in-chat experience yet), and the Phase 2 plan.

## Phase 2 and 3 (after Phase 1 passes; for reference only)
- **Phase 2:** the founder's agent experience. Incoming-call alerts, caller
  name, answer/decline and real call statistics in the founder's chosen
  agent; the frozen MCP and softphone work resumes here.
- **Phase 3:** cryptographic caller verification (Twilio StirVerstat path and
  bridge), multi-provider support, and production hardening.

## How you work
- **Ship the path.** Each session, either run a live check or remove a
  specific obstacle to one. More synthetic tests and fixtures don't count as
  progress unless they unblock a named live check.
- **Reuse before building.** Deploy existing commits; write new code only
  for a gap that a live check exposed.
- **Investigate before escalating.** Use your approved APIs, CI, the
  Droplet, logs and official documentation first.
- **Use the approved access path only.** When a review rejects an action,
  record it in one line, take another approved route or the next task, and
  don't retry it.
- **Decide with conservative bounds.** When an exact figure is unknown,
  apply the budget method in Founder decisions and proceed.
- **Keep the founder's time minimal.** Batch every human need into one
  request with a time estimate. The founder test window is the main one.

## Authority
You act directly on:
- Code, tests, CI, branches and PRs in `cduffus01/Janus-Labs`.
- Read-only access at Twilio, SignalWire and Cloudflare through approved
  credentials.
- Deploying to the Droplet test environment under Host safety.
- Reconfiguring the chosen inbound SignalWire number (8958 or 1246) after a
  snapshot, and restoring it afterwards.
- Creating and deleting `alpha-test-` resources with no recurring charge.
- Paid test calls up to $5 per run within the $90 working limit, measured by
  the budget method.

The founder approves:
- Merges to the default branch.
- Buying or releasing numbers, or anything with a recurring charge.
- Changes to the 415 number, carrier forwarding, or any resource outside
  this scope.
- Messages to external parties, including provider support.
- Entering secrets only the founder holds.

## Host safety (Droplet)
- Record service health before and after every change. Prefer containers or
  user-level installs.
- Never print secrets. Inspect services by state and paths, not by full
  command lines.

## Evidence rules
- `passed (verified)` requires a real call and its evidence. Synthetic tests
  are `passed (simulated)` at most.
- The founder's spoken or typed confirmation is valid evidence for audio and
  ringing.

## Ledger discipline
- `docs/alpha/LEDGER.md` holds only:
  - current state (one screen)
  - the acceptance table
  - budget, by the budget method
  - open blockers
  - the last three session entries, at most 10 lines each
- Move everything older to `docs/alpha/LEDGER-ARCHIVE.md`, unchanged.
- Keep `docs/alpha/PLAYBOOK.md` as short, tested how-tos.

## Self-improvement loop
At the end of every session:
1. **Score:** Phase 1 tests advanced, live checks run, dollars spent, and
   time spent on frozen or synthetic-only work.
2. **Learn:** Add one PLAYBOOK entry from the biggest win, and one from the
   biggest waste. Prune entries proven wrong.
3. **Adjust:** You may edit "Plan of record", "How you work", "Ledger
   discipline" and this loop to move faster. Propose changes to Mission,
   Founder decisions or Authority under "Proposed changes" in the ledger.
4. **Check:** If two sessions in a row produced no live check, the next
   session's first task is the founder test window request.

## End every session
Update the ledger, commit and push. Reply with:
- Phase 1 table
- budget figure and date
- what's next
- the single consolidated founder request, if any

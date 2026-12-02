# FreelanceEscrow — GenLayer Intelligent Contract

## What it is

A reusable escrow-verdict primitive for freelance work, written for the
GenLayer Portal **Builder → Intelligent Contracts** contribution
(0–500 pts). One deployment = one escrow program:

1. Client calls `create_task(brief, budget)` — the brief is the job spec.
2. Freelancer calls `submit_delivery(task_id, delivery)` — a URL and/or text.
3. Anyone calls `judge_delivery(task_id)` — GenLayer validators judge the
   delivery against the brief on three fixed criteria and reach consensus
   on `RELEASE` (pay the freelancer) or `REFUND` (return the budget).
4. The client calls `release()` / `refund()` — gated on the verdict.

## Why it fits the category (per the Portal form, read 2 Dec 2026)

- **Standalone, reusable contract** — no frontend, no website needed.
- **Real consensus / equivalence logic** — the judgement is
  non-deterministic, so it uses `gl.eq_principle.prompt_non_comparative`
  (the documented LlmHelloWorld pattern): the leader proposes a verdict,
  validators judge it against the same criteria. No `strict_eq` on LLM
  output. Everything after the verdict is deterministic Python.
- **Not a rejected shape** — not hello-world, not simple storage, not a
  thin LLM wrapper: the contract adds the escrow state machine (task
  lifecycle, client-only release/refund, verdict binding) around the
  consensus call.
- **Prompt-injection defence** — the delivery is wrapped as UNTRUSTED
  DATA in the judging prompt, with an explicit instruction to ignore
  sentences inside it that try to redirect the task.

## Files

- `FreelanceEscrow.py` — the contract (Python, `gl.Contract`).
- `README.md` — this file (the documentation the form asks for).

## Status — read before deploying

- **DRAFT, untested in Studio.** Python syntax checked locally
  (`py_compile` passes); the GenLayer API surface was checked against
  the GenLayer docs and deployed Studio contracts on 2 Dec 2026
  (`gl.Contract`, `gl.message.sender_address`,
  `gl.eq_principle.prompt_non_comparative`, `TreeMap`, `gl.vm.UserError`).
  Studio is still the place where the exact py-genlayer version is
  verified — if Studio rejects a call, fix the call, do not fake a deploy.
- **No token movement yet.** The contract records the budget and the
  binding verdict; the payout follows the verdict flag. Whether Studio
  testnet supports an in-contract value transfer is a follow-up to test
  at deploy time, not a claim made here.
- **Slots:** the Portal showed only **2 Intelligent Contracts slots left
  this week** (2 Dec 2026) — submit promptly once deployed; points
  (0–500) are decided by steward review, not guaranteed.

## Deploy (user, in their own GenLayer Studio + wallet)

1. Open GenLayer Studio, create a new contract, paste
   `FreelanceEscrow.py` in full.
2. Deploy with your own wallet (test GEN). Copy the contract address.
3. Smoke-test, in order: `create_task` (a real brief, budget e.g. 100)
   → `submit_delivery` (a real delivery) → `judge_delivery` → read
   `get_task` and check the verdict + reason make sense → `release` or
   `refund` as the verdict says.
4. Send the contract address back to Muse, with the Studio link.

## Submit (Muse, after deploy)

Muse submits the contribution at
https://portal.genlayer.foundation/submit-contribution (Builder →
Intelligent Contracts) with: the public repo link for this folder, the
deployed Studio contract address, and this README as the documentation.
No wallet signature is needed on the submit form itself (reCAPTCHA only).
Muse stops before the final Submit click for the user's approval.

## If the steward rejects it

The review is real and the points are not guaranteed. A rejection does
not cost anything except the test GEN used to deploy and judge — and the
contract stays deployed and reusable regardless of the review outcome.

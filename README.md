# FreelanceEscrow — GenLayer Intelligent Contract

## What it is

A reusable escrow-verdict primitive for freelance work, written for the
GenLayer Portal **Builder → Intelligent Contracts** contribution
(0–500 pts). One deployment = one escrow program:

1. Client calls `create_task(brief, budget)` — the brief is the job spec.
   Task ids are sequential from 0; the new id is `get_task_count() - 1`.
2. Freelancer calls `submit_delivery(task_id, delivery)` — a URL and/or text.
3. Anyone calls `judge_delivery(task_id)` — GenLayer validators judge the
   delivery against the brief on three fixed criteria and reach consensus
   on `RELEASE` (pay the freelancer) or `REFUND` (return the budget).
4. Anyone calls `release(task_id)` / `refund(task_id)` — each is gated on
   the stored verdict, so only the verdict's own settlement can execute.

## Why it fits the category (per the Portal form, read 2 Dec 2026)

- **Standalone, reusable contract** — no frontend, no website needed.
- **Real consensus / equivalence logic** — the judgement is
  non-deterministic, so it follows Studio's own `llm_erc20` pattern:
  the leader runs the judge prompt via `gl.nondet.exec_prompt`, and
  validators re-run the same prompt and must agree exactly on the
  verdict via `gl.eq_principle.strict_eq`. Strict equality is practical
  here because the verdict is a single word (`RELEASE` / `REFUND`).
  Everything after the verdict is deterministic Python.
- **Not a rejected shape** — not hello-world, not simple storage, not a
  thin LLM wrapper: the contract adds the escrow state machine (task
  lifecycle, client-only release/refund, verdict binding) around the
  consensus call.
- **Prompt-injection defence** — the delivery is wrapped as UNTRUSTED
  DATA in the judging prompt, with an explicit instruction to ignore
  sentences inside it that try to redirect the task.

## Files

- `FreelanceEscrow.py` — the contract (Python, `gl.contract.Contract`).
- `README.md` — this file (the documentation the form asks for).

## Status — read before deploying

- **Deployed on GenLayer Studio (chain 61999).** Contract address:
  `0x05048d511bad0334E6C99cD4A2FE75B1f3a10F0C`, deployed 4 Dec 2026 by
  `0xD816E4312eFB407dE7CdBaF44CB37C6BAAa3a58a`, deploy tx
  `0xa75eaebc82d9909b52007b000a5a5f65b1158b3355ab07da1504342d8c92237b`
  (explorer: https://explorer-studio.genlayer.com/address/0x05048d511bad0334E6C99cD4A2FE75B1f3a10F0C).
  Before deploying, the schema was verified in Studio (see below).
  Python syntax checked locally (`py_compile` passes). The API surface follows the built-in
  examples of GenLayer Studio v0.123.3 (`gl.contract.Contract`,
  `gl.storage.TreeMap`, `gl.message.sender_address`,
  `gl.nondet.exec_prompt`, `gl.eq_principle.strict_eq`), and the exact
  file in this repo was verified on 2 Dec 2026 to load its schema in
  Studio (Constructor Inputs render, Deploy button appears). Runtime
  behaviour is verified at deploy/smoke-test time — if Studio rejects a
  call, fix the call, do not fake a deploy.
- **Studio gotcha (learned the hard way, 2 Dec 2026):** keep NOTHING
  between the two runner header lines and the imports — no comment
  lines at all. A comment block there makes Studio v0.123.3 fail with
  "Could not load contract schema" (`invalid_contract runner
  malformed`), even though the identical code loads without it.
  Comments inside the class are fine.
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
   `get_task` and check the stored verdict makes sense → `release` or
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

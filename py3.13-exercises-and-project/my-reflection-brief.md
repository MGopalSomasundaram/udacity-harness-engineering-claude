# Reflection Brief — Harness Engineering Capstone

**Name:**
**Date:**

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s): claude-haiku-4-5-20251001
- OS / Python: Linux / Python 3.13.18
- Approx. API spend: $0.1313 for System 1 (check Summary.md). System 2's compression calls cost 12334 input and 393 output tokens for the refund and 11475 input and 614 output tokens for the subscription summaries (check budget.json) dollar amount not itemized. System 4 ran fully offline (0$)

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** The trace for claims_05_auto_collision.jsonl shows the following stop_reason sequence: Turn 1: tool_use → Turn 2: tool_use → Turn 3: tool_use → Turn 4: end_turn. In Turn 1, the agent called lookup_policy and multiple record_claim_fact tools; Turn 2 executed classify_claim and assess_severity; Turn 3 executed route_to_adjuster; and Turn 4 terminated. Termination is decided in claims_intake/loop.py by the run() function, which checks response.stop_reason after each model response. When the value is "tool_use", tool results are executed and appended to the conversation so the loop continues; when the value is "end_turn", the function returns the final state and stops. Evidence from my run is the stop sequence recorded in claims_05_auto_collision.jsonl: tool_use → tool_use → tool_use → end_turn.

2. **Anti-pattern.** One anti-pattern checked by test_antipatterns.py is using a hardcoded loop limit such as for turn in range(3) or while count < 5 to control execution. The test ensures that the agent relies on the model's stop_reason instead of an arbitrary numeric cap. In my run, claims_05_auto_collision.jsonl required 4 turns before reaching end_turn, with routing occurring on Turn 3 and final termination on Turn 4. If the loop had been restricted to only three turns, the workflow would have ended before the model explicitly signaled completion. This would prevent the claim from terminating cleanly according to the agentic loop design.

3. **Tool design.** classify_claim and assess_severity have overlapping inputs because both operate on the claim facts collected earlier through the record_claim_fact tools. Their descriptions prevent misrouting by assigning different responsibilities: classify_claim determines the claim category and confidence level, while assess_severity determines the seriousness of the loss and required handling. In claims_05_auto_collision.jsonl, classify_claim returned "claim_type": "auto" with "confidence": 1.0, while assess_severity returned "severity": "high" because the vehicle was totaled and the policyholder suffered injuries. Structured tool errors are also valuable because they provide fields such as error category and retryability. If lookup_policy returned a structured error indicating an invalid policy ID, the agent could decide whether to retry, request corrected information, or escalate; a generic string error would not provide enough information to support that decision automatically. 

4. **Your numbers.** The claim in claims_05_auto_collision.jsonl required 4 turns and consumed 15,086 input tokens and 926 output tokens in total. The per-turn token usage was: Turn 1 (2,802 input / 525 output), Turn 2 (3,780 input / 222 output), Turn 3 (4,166 input / 148 output), and Turn 4 (4,338 input / 31 output). The claim outcome was a successful route_to_adjuster action for the "auto" queue after the claim was classified as an auto collision with 1.0 confidence and assessed as high severity. The increasing input-token count across turns shows how prior messages, tool outputs, and claim facts accumulate in the conversation context as the agent progresses through policy lookup, classification, severity assessment, routing, and final termination.

### System 2 — Context strategy

5. **The reduction.** According to budget.json, the context budget was reduced from 38,708 baseline tokens to 17,008 assembled tokens, a 56.06% reduction. The per-section token counts were case_facts (204), resolved_refund (406), resolved_subscription (627), and active (15,789). The active section clearly dominates the assembled context, accounting for 15,789 of 17,008 tokens (about 93% of the final context). It is kept verbatim because it contains the ongoing conversation that the model must reason about in the next turn, while older resolved discussions can be compressed without losing information needed for current decision-making. Evidence comes directly from budget.json.

6. **Summarize vs preserve.** The context strategy preserves the active issue exactly as written and summarizes only resolved issues. This is reflected in the token counts from budget.json: the resolved sections were compressed to 406 tokens (resolved_refund) and 627 tokens (resolved_subscription), while the active section remained at 15,789 tokens. The compression statistics further show that the refund conversation was reduced from 12,334 input tokens to 393 output tokens, and the subscription conversation from 11,475 input tokens to 614 output tokens. These numbers demonstrate that completed conversations are summarized into compact factual records, whereas the active conversation is preserved byte-for-byte so the model can continue reasoning over all current details.

7. **Facts block.** Comparing eval.jsonl and eval_control.jsonl, the only regression occurred on Q6, which asked for the structured status of the payment-method update issue. In eval.jsonl, the model correctly answered payment_update_status: in_progress, and the test passed. In eval_control.jsonl, the same question failed because the model responded that no structured status token was available, even though the active conversation was still present. All other questions that were shown in both evaluations passed, indicating that the missing information specifically came from the removed case facts block. This demonstrates that the facts block is essential for reliably preserving structured information such as status fields, even when related conversational context remains elsewhere in the assembled prompt.

### System 3 — Claude Code config

8. **Path-scoped rules.** `.claude/rules/tests.md`'s frontmatter:
```yaml
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
```
This is better than a directory-level `CLAUDE.md` for a cross-cutting convention like test-file rules, because co-located test files live scattered across `src/components/`, `src/pages/`, `src/api/`, and `src/db/` simultaneously (per the repo layout in `CLAUDE.md`). A directory-level file would need to be duplicated into every one of those directories, or hoisted to a shared ancestor that also picks up irrelevant files. One glob-scoped rule activates precisely when Claude touches a matching file, regardless of where in the tree it lives - confirmed by `test_ac_02_06_test_file_matches_react_and_tests`, which checks that a test file under `src/components/` correctly matches *both* the React rule and the tests rule at once.

9. **Forked skill.** `.claude/skills/deploy-check/SKILL.md` frontmatter:
```yaml
context: fork
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(git status:*)
  - Bash(git diff:*)
  - Bash(git log:*)
  - Bash(git rev-parse:*)
  - Bash(git ls-files:*)
  - Bash(gh pr view:*)
  - Bash(gh pr checks:*)
```
Running forked keeps the verbose intermediate output - file enumeration, diff parsing, `git status` noise - out of the main session; only the structured pass/fail summary returns. Read-only `allowed-tools` means the check structurally cannot push, deploy, or modify files, even if the model tried. Without `context: fork`, every deploy check would dump raw git output into the calling session's context on every invocation, burning tokens and drowning the actual conversation. Without the read-only allowlist, a future edit to the skill file could silently grant `Write` and the check would gain the ability to modify state during what's supposed to be pure verification - the skill file itself says exactly this: "even if a future maintainer adds `Write` here, the team's `/review` command should catch the change."

10. **Scope.** Validator output: `OK` (exit 0), confirming the hierarchy resolves cleanly. Project-level example: `./CLAUDE.md` plus `.claude/rules/*.md` (e.g. `api.md`, `react.md`, `tests.md`) - shared via git, loaded into every teammate's session automatically. User-level example: `~/.claude/skills/deploy-check-strict/` - the skill file itself documents this: "If you want a stricter personal variant... create a parallel skill in `~/.claude/skills/deploy-check-strict/`... Your variant will not affect teammates and will not be committed to the repo."

### System 4 — Orchestration

11. **Push work down.** The shift run printed shift C: 0 new defects against a warm tier seeded with 40 total defect rows (fixtures/defects.json). The named indexed query is WarmStore.defects_since() in shift_monitor/warm.py: SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?, run against an indexed ts column. The model never sees the full 40-row history because gather_new_defects is a pure passthrough to this SQL call with no Python-side filtering (confirmed by test_gather_new_defects_has_no_python_side_filtering) - the WHERE/LIMIT happen inside SQLite before any row reaches the prompt, so only whatever handful of rows matched the time window ever gets built into context, regardless of how large the warm tier grows over months of shifts.

12. **Crash recovery.** recovery.py sets STALE_RESUME_THRESHOLD_MINUTES = 30. decide() returns "resume" only when the manifest has incomplete steps and now - last_step.ts <= 30 minutes; otherwise "fresh". The test suite pins the boundary exactly: test_recovery_decide_truth_table[30-False-resume] and [31-False-fresh] confirm the cutoff is inclusive at 30 minutes. A fresh restart with an injected summary is more reliable past that window because the working set has likely moved on - a new shift's data may have arrived, or a root cause may already be understood - so blindly resuming risks reasoning over context that no longer matches reality, whereas a fresh start with a compact summary of what the crashed run already found discards only the stale partial reasoning, not the actual findings.

13. **Small state.** data/hot_state.json is 643 bytes, well under the ~5 KB budget. This matters because shift_monitor runs once per shift indefinitely - the same file is read and rewritten on every future invocation forever. HotState structurally caps this (test_hotstate_rejects_more_than_20_hashes): without that cap, recent_defect_hashes would grow without bound as more shifts ran, and every future shift's prompt would get proportionally larger, slower, and more expensive. Keeping it near-constant (643 B today, regardless of how many shifts preceded it) is what keeps the system's per-invocation cost flat over its entire operational lifetime instead of growing linearly with shift count.

---

## Part 2 — Synthesis

14. **Three layers.**
    → Model:claims_intake/tools.py's TOOL_SCHEMAS (e.g. classify_claim's enum-constrained input_schema) - this is literally what Claude is told it can do; the model layer is the reasoning inside Claude, exposed only through what the tools and prompts describe.
    → Harness:claims_intake/loop.py's run() function - the stop_reason-driven while True: loop, budget checks, and tool-result feedback - decides when to call the model again and when to stop.
    → Orchestration:shift_monitor/recovery.py + manifest.py + fork.py - session-level concerns spanning multiple invocations over time (crash recovery, fork-and-merge, tiered warm/cold state) that exist above any single agentic loop.

15. **Deterministic vs prompt.**  Deterministic (enforced in code): System 4's HotState size cap (test_hotstate_rejects_more_than_20_hashes, write_atomic) guarantees hot_state.json never exceeds budget no matter what the model outputs; System 3's deploy-check allowed-tools allowlist (no Write) makes it structurally impossible for the skill to push or deploy. Prompt-guided: System 1's confidence >= 0.6 threshold between classify_claim/route_to_adjuster and escalate_to_human - nothing in loop.py enforces that number in code; the model is trusted to follow it. Enforce in code when a failure is catastrophic or invisible until too late (state bloat, an unauthorized write); use prompt guidance when the decision is genuinely judgment-based over ambiguous, case-specific facts, where a hard rule would misfire on edge cases.

16. **Context, two faces.** System 2 compresses within one continuous conversation: resolved segments shrink to 516/360 tokens, case_facts stays a fixed 204-token block, the active segment stays byte-exact at 15,789 tokens - 38,708 → 16,851 total (56.47% reduction), all inside one transcript. System 4 compresses across invocations that don't even share a process: each shift is a fresh CLI call, so instead of summarizing a transcript, it filters at the SQL layer before anything reaches a prompt (defects_since()'s indexed WHERE ts > ?) and persists only a fixed ~5 KB snapshot (643 bytes actual) between runs - no conversation history at all survives between shifts. Same principle - never make the model re-read more than it needs right now - different mechanism: summarize-and-position text within one window vs. filter-at-the-source and persist a tiny structured snapshot between windows that don't overlap in time.

17. **Reliability you can't see in one run.** test_recovery_decide_truth_table's boundary cases ([30-False-resume], [31-False-fresh]) and test_hotstate_rejects_more_than_20_hashes guarantee behavior at exact edges that a single successful run would never exercise - a lucky shift with only 3 defect hashes, or a crash recovered at minute 5, looks identical whether or not the 20-hash cap or the 30-minute boundary is implemented correctly at all. This matters before shipping because production shifts will eventually land exactly on these edges (a bad week with >20 distinct defects; a crash recovered at minute 31), and you want confidence those paths work before the first time they happen for real.

18. **Blast radius.**  System 3's deploy-check: its allowed-tools are entirely read-only (Read/Grep/Glob/Bash(git status|diff|log|rev-parse|ls-files:*)/Bash(gh pr view|checks:*)), so it structurally cannot push, deploy, write files, or run migrations even if the model tried - worst case is a human trusts a wrong pass/fail verdict and ships anyway. The kill switch is the allowed-tools list itself: since it's config, not code the skill can rewrite, tightening or removing it (or deleting the skill file from .claude/skills/) instantly and completely disables any capability beyond read-only inspection - no runtime flag needed, because the enforcement point is the tool-availability boundary Claude Code checks before any tool call is dispatched.

---

## Part 3 — Honest assessment

19. **What broke.** System 1's venv installed httpx>=0.28, which dropped the proxies kwarg that anthropic==0.39.0's client init relies on, raising TypeError: Client.__init__() got an unexpected keyword argument 'proxies' inside client.py's make_client(). Fixed by pinning httpx==0.27.2/httpcore==1.0.5 in that venv specifically. Applying that same fix inside System 2's venv then broke it a second way: anthropic==0.39.0 has no messages.count_tokens method, so retail_context/tokens.py's count() raised AttributeError: 'Messages' object has no attribute 'count_tokens'. Fixed by reinstalling anthropic==0.69.0 specifically in System 2's venv - underscoring that each system's SDK pin is load-bearing and not interchangeable across environments.

20. **What you'd change.** I'd pin exact httpx/httpcore versions (or ship a lockfile) in each system's own pyproject.toml instead of leaving them as unpinned transitive dependencies. Leaving pip free to resolve "whatever's newest" is exactly what caused the proxies TypeError, and cost two separate debugging cycles across two different systems before landing on the right combination for each.

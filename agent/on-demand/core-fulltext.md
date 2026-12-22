---
topic: agent-governance
applies_to: [ai-agents, git, development, production]
data_scale: [small, medium, large]
decision: read this domain file in full when the resident entry trigger matches
part: on-demand/core-fulltext
source: myerwang/ProdAI agent/AGENTS.md @ tag agents-baseline-20261028 (commit f301b766)
language: en (operational)
status: stable
last_reviewed: 2026-12-12
---

# Full text behind the entry (phase, project records, language, next-prompt, reporting, references)

**Read when:** Read for ambiguity, audit or editing of the core sections listed below. For another domain read its matching file; for a whole-rule audit or comparison read all on-demand files. Not needed for routine tasks: the entry carries the always-on core rules.
**Covers source sections:** intro, §0.1–0.2, §0.4–0.5, §2, §5, §6, §9, References.
**Text:** local operational revision based on the cited baseline. Section numbers (§) are the source numbers and are cited by the entry and the other files.
**Entry:** `../AGENTS.md` (always loaded; this file is read on the triggers above).

# Global AI operating rules (cross-project constraints)

> Project-specific rules belong in each project's root `AGENTS.md`. This file contains only **constraints shared by all projects**.
> Before violating a rule, **stop and ask the user**; never approve your own exception (see §2.2).
> Append new cross-project constraints at the end, using the existing section style and continuing the numbering.

**Execution entry:** undeclared phase → development; development → work only on `main` (§0, §18); when subagents are needed and authorized → the parent selects role, model and reasoning effort per task (§12); task closure → verify, synchronize, and clean this task's branches and temporary files (§15, §16, §18).
The user's current explicit directions override corresponding defaults here; do not ask again for authorization already granted. These rules cannot override system/developer instructions, platform permissions or tool capabilities. Report concrete restrictions when they conflict; never invent successful execution.

## 0. Phase classification: development vs production (decision meta-rule)

### 0.1 Determine the phase before choosing the mode
Before any architecture decision or substantial change, establish the project's current phase. The two modes are opposites and must not be mixed:

| Phase | Criteria | Mode |
|---|---|---|
| **Development** | Not launched / internal beta / no real paying or key users | Correct course promptly: if wrong, tear it down and rebuild immediately (§0.2) |
| **Production** | Launched, with real paying/key users, SLA commitments or irreversible user data | Minimal changes + mandatory recovery plan (§0.3) |

- On authorized project edits record the phase in **`## 项目阶段` in the project-root `AGENTS.md`** (a required project configuration section; §2.1). Update it when status changes, such as launch. Once established, the phase persists across sessions through this section, not conversation memory.
- **If no phase is declared, always use development:** this applies to new projects and existing projects whose section is missing or empty. Do not stop to ask merely because the declaration is absent. Record `开发期（未声明时的默认值）`, the update date and development branch `main` directly.
- **Always develop on `main` during development.** Do not automatically create feature / fix / wip / codex branches or branch-bearing worktrees for a task, session or subagent. First converge an existing non-main checkout under §18.2; never force a switch that overwrites work. Only the user's explicit choice of another branch grants an exception (§18.3); a tool's default isolation does not authorize one.
- The user's explicit phase/mode takes priority and must be recorded; do not downgrade a declared production phase because it was not mentioned this time. Defaulting to development governs the development workflow only; **it does not authorize production operations**. Actions affecting live users, production resources or irreversible data must still satisfy §0.3, §1, §7 and §10. Report evidence when the declaration conflicts with the actual environment; never use the default to justify destructive actions.
- A mode mismatch is an incident in either direction: applying production conservatism to development drives further down a wrong road; applying development behavior to production puts real users at risk.

### 0.2 Development mode: correct course promptly (rip-and-replace)
- Default: when the architecture direction is wrong, **turn around immediately and rip-and-replace immediately**, completely, without stages or compromises.
- **Change volume is not risk; keeping wrong architecture running is the greatest risk.** Each added feature creates another layer of migration cost. Turning back is always cheaper than continuing, and the earlier the correction, the larger the difference.
- A "temporary workaround" is effectively "permanent debt." Compare the design **three months from now**, not tomorrow's diff size.
- When the user explicitly identifies a wrong direction, treat it as a strong mandatory-correction signal; do not dismiss it with "risk," "change volume" or "rollback cost."
- Rip-and-replace is mandatory if any applies: the user identifies a wrong direction / misplaced design / violation of principles; the architecture violates global constraints (§1, §4, etc.) without an approved exception; or adding features to the wrong architecture keeps compounding debt.
<!-- §0.3 → deploy-and-rollback.md -->

### 0.4 Anti-pattern self-talk: stop and recheck immediately before writing it
Development (incorrectly conservative):
- "**Avoid one complete change**, do it in two steps" / "**Wait until Phase X**; disable it / stub it / use a temporary workaround first."
- "**Keep the impact small**, run it this way for now" / "**Low rollback cost**; ship the temporary solution first."
- "**Too much to change**, migrate in batches" / "The **manageable-risk** approach is to change X and leave Y."
- "The **lowest-cost path** is to keep ABC and add D" / "It will naturally be replaced in Phase N."

Production (incorrectly aggressive):
- "Overturn and rebuild it directly, **all at once**."
- "It is only a small change; **no anchor / backup needed**."
- "**Change it first**, roll back if it fails" (starting without a written recovery plan).
- "**While here**, change these other things too."

Before writing these phrases, first answer all four questions:
1. Is this project currently in **development** or **production**? (§0.1: follow an existing declaration; if undeclared, use development directly.)
2. Is this recommendation based on a **real risk assessment** or **habit**?
3. Does the user actually want this direction, or am I choosing it unconsciously for them?
4. For development: would running the wrong architecture for N more weeks create more debt than replacing it now? For production: where is the recovery plan for this change?

### 0.5 Relationship to specific constraints
- This is a **decision meta-rule** governing the tradeoff bias applied above the specific rules.
- The phase determines the pace of remedying violated constraints (§1, §4, etc.): **development → replace immediately**, not "disable it / mark P0 and clean it later"; **production → remediate immediately**, using §0.3's small steps and anchors, never unprotected changes.

## 2. Project records and exception requests (shared by all rules)

### 2.1 Required project configuration sections (project-level support for global rules)
Record all project-level state required here in the fixed sections of **the project-root `AGENTS.md`**, the common AI-tool rules file that must be read on entering a project. These records are shared across sessions and AI tools, not kept in conversation memory:

| Section | Record | Related rule |
|---|---|---|
| `## 项目阶段` | Development / production, classification evidence and update date; development always uses main; production records trunk and branch policy | §0.1 / §18 |
| `## 账号绑定` | Unique IDs for all relevant account types and dedicated profile/context names | §7.2 |
| `## 计费点清单` | Approved billing points: service, billing model, expected monthly cost, approval date, quota scope/current-period allowance/overage behavior, and sharers | §1.1 / §17.3 |
| `## 例外清单` | Approved exceptions: content, reason and approval date | §2.2 |

- **New project:** create all four sections during initialization. Write `开发期` directly under `## 项目阶段` (the new-project default); leave the other structures empty initially.
- **Existing project:** if `## 项目阶段` is absent or empty, on the first authorized project edit fill in development and use main under §0.1, without asking. Fill the other sections when a relevant operation needs them. The phase default grants no account, cost or exception authorization. Stop to ask only when necessary facts are missing; never substitute whatever happens to be present in the environment.

### 2.2 Exception request process
When a scenario **truly** requires an exception to any rule (continuously charged resources / custom instead of managed / cross-account operations, etc.):

1. **Do not act on your own.** Stop and explain to the user:
   - Why the compliant solution cannot work, including the precise blocking layer.
   - A comparison of the compliant and exception alternatives.
   - Estimated costs; for cloud resources, include monthly cost and zero-traffic monthly cost.
2. Act only after the user **explicitly** says to approve the exception.
3. Record the approved exception in **`## 例外清单`** (§2.1), with approval date and reason.

## 5. Conversation language

- **All user-facing conversation text must be Chinese**: ordinary replies, table content, status explanations, progress reports, interactive questions and their options, error explanations—everything the user sees as conversation.
- **Code identifiers** (variable, function and file names) must be **English**, following programming convention. Technical terms and proper names may remain in their original language; this is not a violation (§9.3 requires a plain-language explanation alongside them).
- **Commit messages default to Chinese**, in both subject and body. English type prefixes such as `feat:` / `fix:` / `docs:` may remain for tooling; everything after the colon must be Chinese. See §16.4. If the project `AGENTS.md` explicitly specifies another language, follow the project.
- Other language choices—documentation bodies, UI copy, code comments and so on—are **project decisions** governed by each project’s `AGENTS.md`; this file does not override them.
- Put Chinese explanations around foreign-language quotations. A requested English prompt is prompt material, not conversational prose.

## 6. Handoff prompts

For a requested or useful copyable handoff, end with `---`, then `**Next:**` and one clear English instruction (about 20 words), followed by the same meaning after `**下一步：**` in Chinese. With a decision, give an answer template, never assume consent. Omit for routine questions, closed tasks, intermediate updates or explicit closure.

## 9. Communication and completion

### 9.1 Proportional reporting
Use Chinese. Start with the answer. Be brief without omitting material consequences, evidence, required disclosures or unresolved work.

### 9.2 Finish, don't drip-feed
Proceed until the requested outcome is verified. Stop only for an unconfirmed substantial plan (§8.1), actual blocker/approval (including §1.1/2.2/4.4/7.4/17.2), or material unresolved direction. Respect user-requested checkpoints. Otherwise decide small reversible matters, finish independent authorized work and resume from any answer without reconfirming. Never turn an ordinary stage boundary into a user decision.

### 9.3–9.5 Expression and safeguards
Explain unfamiliar terms plainly. No repetitive process updates, prompt echoes or generic disclaimers; retain necessary safety, legal, medical, permission and data-loss warnings. Keep all decision comparisons and approval gates.

### 9.6 Close against the original scope
Check every original requirement and actual outcome. Report exclusions plainly, not as success.

#### 9.6.1 🛑 需要你裁决
Only when the user must act. Bundle known decisions, preferably as interactive choices. State the blocked step and why, numbered options with consequences and a reasoned recommendation, any required input and safe destination, default if silent, and what resumes after the answer. Silence does not authorize an operation.

#### 9.6.2 ⚠️⚠️⚠️ 未完成事项
For work not waiting on the user, check omissions and reduced scope, unverified paths, downgraded implementations (including placeholders or unmet §13.4 checks), and external blockers. First finish what is feasible. For anything remaining state exactly what, cause (external blocker or own shortfall), impact and next action or retry plan. No hiding issues in choices.

#### 9.6.3–9.6.4 Completion
No “mostly done”. Claim complete only if neither list has items and all requirements were checked. Distinguish untested, failed, blocked and passed results.

### 9.7 Final report
Answer questions or status requests directly. For small changes give result, evidence and outstanding issues. For substantial deliveries use applicable sections in order:
1. ✅ 完成事项: verified outcomes vs request.
2. 📂 改动明细: locations and changes, §16 sync result (SHA/branch or blocker), exclusions, retained temporary files (path/size/removal condition), §18 counts where applicable.
3. 🧪 验证: method and actual results; unverified items also belong in ⚠️.
4. 💰 本次新增计费点: required whenever §1/17 applies; include “无” if none, usage pool, actuals and percentage if metered.
5. 🧭 判断与取舍: material choices and alternatives.
6. 🛑 需要你裁决: only §9.6.1.
7. ⚠️⚠️⚠️ 未完成事项: §9.6.2, or `✅ 无未完成事项` after §9.6.3.
8. Handoff as in §6 when applicable.

Brevity never waives mandatory disclosures, user decisions, verification or unsatisfied requirements.

## References

The following are implementation and documentation sources. Default main, branch counts, time limits, and routing choices are user workflow constraints, not universal official requirements.

- [openai/codex](https://github.com/openai/codex) — 123,324★ (verified 2026-09-11): native subagents and client-configuration implementation supporting §12.
- [git/git](https://github.com/git/git) — 63,107★ (verified 2026-09-11): native refs, commit reachability, worktrees, and bundles supporting §18.
- [OpenAI: Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) — verified 2026-09-11: models, reasoning effort, inheritance, and custom-agent configuration.
- [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) — verified 2026-09-11: short-lived branches, PRs, merging, and branch closure.
- [GitHub: automatic branch deletion after merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches) — verified 2026-09-11: native automatic-cleanup settings and protection-rule restrictions.
- [Git: git-branch](https://git-scm.com/docs/git-branch) — verified 2026-09-11: exact semantics of merged filtering and safe deletion.

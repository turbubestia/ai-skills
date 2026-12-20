# AGENTS.md — Skill decision router

Use this file when working in this repository, or in a project that uses the
skills from it. This file **routes**; the `SKILL.md` files are **authoritative**.
A skill's frontmatter `description` says the skill *may* apply — this file
decides *which* skill applies and *when*.

## How to use this file

1. Classify the request by intent (see [By intent](#by-intent)).
2. Check the current artifact state in `.issues/` (see [By artifact state](#by-artifact-state)).
3. Load **only** the chosen skill's `SKILL.md` and follow it exactly.
4. Never act from this router alone, and never load all skills up front.

## By intent

| Request sounds like | Load | Evidence to look for |
| --- | --- | --- |
| "Draft a spec / contract", "explore this idea or document", "what are the design options?" | [draft-spec](./.agents/skills/draft-spec/SKILL.md) | Vague idea, source document, or unresolved design choices; no spec yet |
| "Refine / formalize / clarify the requirements", "write acceptance criteria", "lock the requirements" | [refine-requirements](./.agents/skills/refine-requirements/SKILL.md) | Draft spec or raw request; requirements not yet testable or not `LOCKED` |
| "Analyze the impact", "what files change?", "map this to the codebase" | [requirement-analysis](./.agents/skills/requirement-analysis/SKILL.md) | A `LOCKED` `.plan.request.md` exists |
| "Plan the implementation", "break this into phases / steps", "what should I build first?" | [plan-implementation](./.agents/skills/plan-implementation/SKILL.md) | A `.plan.analysis.md` exists |
| "Write / review TypeScript or React code", "design a domain model, hook, or component" | [ts-code-style](./.agents/skills/ts-code-style/SKILL.md) | TS/React code in scope, in any phase |
| None of the above | No skill | Do the task directly; do not force the feature workflow onto it |

## By artifact state

Artifacts live in `.issues/` and share one kebab-case `{issue_name}` across all
four files. Check what exists before choosing:

| State in `.issues/` | Next skill |
| --- | --- |
| No artifact for this feature | [draft-spec](./.agents/skills/draft-spec/SKILL.md) — or [refine-requirements](./.agents/skills/refine-requirements/SKILL.md) if the user explicitly wants requirements formalized from an already-clear request |
| `{issue_name}.spec.md` only | [refine-requirements](./.agents/skills/refine-requirements/SKILL.md) |
| `{issue_name}.plan.request.md`, latest iteration not `LOCKED` | [refine-requirements](./.agents/skills/refine-requirements/SKILL.md) — append a new iteration; preserve prior iterations 100% intact |
| `{issue_name}.plan.request.md` is `LOCKED`, no analysis yet | [requirement-analysis](./.agents/skills/requirement-analysis/SKILL.md) |
| `{issue_name}.plan.analysis.md`, no plan yet | [plan-implementation](./.agents/skills/plan-implementation/SKILL.md) |
| `{issue_name}.prompt.md` exists | Implement from the plan; do not re-plan unless asked. Apply [ts-code-style](./.agents/skills/ts-code-style/SKILL.md) for TypeScript/React code |

If the user asks to work in chat, or provides no specification / `plan.request`
document, run the same skill in **in-chat mode**: present the result as a
clearly labeled section in the conversation instead of writing a file. The
skill's structure, gates, and boundaries still apply.

```mermaid
flowchart TD
    Start["Request received"] --> Intent{"Intent: specify, refine,<br/>analyze, plan, or code?"}
    Intent -->|"specify"| Draft["draft-spec"]
    Intent -->|"refine"| Refine["refine-requirements"]
    Intent -->|"analyze"| Analysis["requirement-analysis"]
    Intent -->|"plan"| Plan["plan-implementation"]
    Intent -->|"code / review"| Code["ts-code-style"]
    Intent -->|"none"| Direct["Do the task directly"]
    Draft --> State{"Check .issues/ state"}
    Refine --> State
    Analysis --> State
    Plan --> State
    State -->|"earlier phase missing"| Earliest["Use the earliest missing phase"]
    State -->|"prerequisite present"| Chosen["Load chosen SKILL.md and follow it"]
    Earliest --> Chosen
    Code --> Chosen
```

## Gates and boundaries

Each phase has a hard boundary. Do not cross it even if the user asks for
"everything at once" — finish the current phase, then route to the next.

| Phase | Must not | Exit condition |
| --- | --- | --- |
| draft-spec | Write code or pseudocode; mark anything `LOCKED` | Reviewable spec with open questions and unaccepted proposals clearly marked |
| refine-requirements | Write code or pseudocode; overwrite prior iterations | Latest iteration is `LOCKED` only when no open design choices remain |
| requirement-analysis | Write code or pseudocode; define *how* | Analysis with architectural impact, file impact map, boundary analysis, and verification checklist |
| plan-implementation | Edit source/build files; include code snippets or pseudocode | Plan with phases, exit criteria, validation commands, and traceability to the analysis |
| ts-code-style | Replace requirements, analysis, or planning | Code follows the domain / hook / UI separation, naming, and testing conventions |

## Cross-cutting rules

- **Preserve accepted decisions.** Read an existing artifact fully before
  updating it. Do not promote a proposed design note into a requirement
  without user confirmation.
- **Naming.** `{issue_name}` must match across `.spec.md`, `.plan.request.md`,
  `.plan.analysis.md`, and `.prompt.md`. Each skill defines its own priority
  (attached artifact, then active Git branch, then a slug of the request) —
  follow the loaded skill.
- **Ambiguity.** If two routes are plausible and the choice changes the output
  artifact, ask one focused question. Otherwise pick the earliest missing
  phase and state the assumption.
- **Examples are illustrative.** The `examples/` under `ts-code-style` show one
  possible domain / hook / UI split; do not copy the layout mechanically.

## Maintaining this router

When adding or changing a skill: update its frontmatter `description` (the
trigger), add or adjust its route here, and add a row to the README table.
This file summarizes and routes only — never duplicate a full `SKILL.md` body
into it.

# ai-skills

A personal collection of reusable AI agent skills, used across my projects.
Each skill is a portable folder containing a `SKILL.md` (with trigger metadata
in its frontmatter) and, where useful, supporting examples. The skills cover a
structured feature workflow — from an initial idea to an implementation plan —
plus coding standards for TypeScript and React.

## For AI agents — read this first

Before doing anything in this repository, or in a project that uses these
skills, read [AGENTS.md](./AGENTS.md). It is the decision router: it maps a
request and the current state of the `.issues/` artifacts to exactly one skill
to load. Then load only that skill's `SKILL.md` and follow it — do not load
every skill up front, and do not act from the summaries below alone.

## What this is (and is not)

- **Is:** a library of skill definitions for agent-based development workflows.
- **Is not:** an application or library. There is no build, test, or runtime
  code here; the skills themselves are the product.

## Skills

| Skill | Purpose | Input → Output | Use when |
| --- | --- | --- | --- |
| [draft-spec](./.agents/skills/draft-spec/SKILL.md) | Turn an idea or source document into a reviewable specification or contract | Idea / document → `.issues/{issue_name}.spec.md` | Starting a feature; design options need exploring before requirements |
| [refine-requirements](./.agents/skills/refine-requirements/SKILL.md) | Formalize a draft or raw request into testable requirements with acceptance criteria | Spec / request → `.issues/{issue_name}.plan.request.md` (append-only iterations, ends `LOCKED`) | Refining, formalizing, or clarifying what a feature must do |
| [requirement-analysis](./.agents/skills/requirement-analysis/SKILL.md) | Map locked requirements to the codebase: what must change, not how | `LOCKED` `.plan.request.md` → `.issues/{issue_name}.plan.analysis.md` | Analyzing implementation impact and file-level change scope |
| [plan-implementation](./.agents/skills/plan-implementation/SKILL.md) | Turn an analysis into a phase-by-phase implementation plan with exit criteria and validation commands | `.plan.analysis.md` → `.issues/{issue_name}.prompt.md` | Planning implementation steps before writing code |
| [ts-code-style](./.agents/skills/ts-code-style/SKILL.md) | TypeScript and React coding standards: domain / hook / UI separation, naming, testing | TS/React code or design → guidance applied to the code | Designing or reviewing domain models, hooks, components, or tests |

## Feature workflow

```mermaid
flowchart LR
    Idea["Idea or source document"] --> Draft["draft-spec"]
    Draft --> Spec[".issues/{issue_name}.spec.md"]
    Spec --> Refine["refine-requirements"]
    Refine --> Request[".issues/{issue_name}.plan.request.md<br/>(LOCKED)"]
    Request --> Analysis["requirement-analysis"]
    Analysis --> AnalysisDoc[".issues/{issue_name}.plan.analysis.md"]
    AnalysisDoc --> Plan["plan-implementation"]
    Plan --> Prompt[".issues/{issue_name}.prompt.md"]
    Prompt --> Implement["Implementation<br/>(ts-code-style if TypeScript/React)"]
```

The workflow can be entered at any phase whose prerequisite artifact already
exists. Each phase has a hard boundary — the first four skills never write
implementation code — and the details live in their `SKILL.md` files and in
[AGENTS.md](./AGENTS.md). When no file-based artifact is wanted, the same
skills run in in-chat mode instead of writing under `.issues/`.

## Using these skills in a project

Add this project as a folder to the harness workspace, for instance, in vs
code use `Add Folder to Workspace`.

## Adding a skill

1. Create `.agents/skills/{skill-name}/SKILL.md` with `name` and a
   trigger-focused `description` in the frontmatter.
2. Add a row to the table above and a route in [AGENTS.md](./AGENTS.md).
3. Keep the `SKILL.md` body authoritative; the README and `AGENTS.md` only
   summarize and route.

## License

MIT — see [LICENSE](./LICENSE).

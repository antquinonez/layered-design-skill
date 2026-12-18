---
name: layered-design
description: >
  Use when designing a multi-step feature or refactoring that requires
  upfront architectural planning before implementation. Provides a structured
  approach for writing design documents in an untracked designs/ directory,
  reviewing them for consistency, and then implementing layer by layer.
  Triggers when the user asks to "design", "plan", or "write designs" for
  a feature.
license: MIT
---

# Layered Design Process

A structured approach for designing features before implementing them.
Produces design documents in an untracked `designs/` directory, reviews
them for correctness, then implements layer by layer.

## When to Use

- Multi-file feature additions
- Architectural changes affecting multiple modules
- Porting code between projects

Small tasks -- a single concern, no new cross-module API, one set of
acceptance criteria -- may collapse to a single overview document whose
Layer summary carries the plan. Review it yourself against the Phase 3
checklist and implement in one pass.

## Phase 1: Research

Before writing any design:

1. **Understand the change surface** -- read all files that will be created
   or modified. For ports: read the source code being moved. For new features:
   read existing modules that set conventions. Use a subagent for large
   codebases, if your environment supports one.
2. **Map the integration surface** -- understand where new code connects to
   existing code. Read existing modules, their exports, their type
   definitions, their tests.
3. **Trace dependencies** -- identify what depends on what. Document the
   dependency graph. For ports: what does the source code depend on that the
   target doesn't have?
4. **Identify constraints** -- what must stay backward-compatible? What
   internal APIs are you building on? What patterns does the codebase follow?

## Phase 2: Write Designs

Create an untracked `designs/` directory. Add it to `.gitignore` -- a
repo-visible change; keep it out of feature commits, or use
`.git/info/exclude` to leave no repo footprint.

### File structure

```
designs/
  00-overview-<feature-slug>.md  # Architecture, layer summary, dependency order
  01-L1-<name>.md                # Layer 1 design
  02-L2-<name>.md                # Layer 2 design
  ...
  NN-LN-<name>.md                # Layer N design
```

Use a `<feature-slug>` suffix to avoid collisions when the `designs/`
directory already has other work. For example: `00-overview-rag-utilities.md`.

### Overview document (00-overview-<feature-slug>.md)

Must include:

- **Objective** -- what the feature does in 1-2 sentences
- **Source material** -- for ports: what code is being ported, with file paths
  and line counts. For new features: reference patterns, prior art, issue
  documents, or RFC sketches that inform the design.
- **Layer summary** -- table with layer number, what it adds, files
  created/modified, backward-compatibility note (e.g. "Yes -- new exports only")
- **Dependency order** -- explicit ordering with dependency edges. If L2
  depends on L3, say so and split L2 into sub-layers
- **Key design principles** -- 3-5 rules governing the design
- **Adaptation notes** -- for ports: what changes from source to target.
  For new features: key decisions vs. any prior sketch or issue description.
- **Exports strategy** -- what public exports need updating per layer
- **Testing strategy** -- how each layer is tested

### Layer documents (01-L1-..., 02-L2-..., etc.)

Each layer document must include:

- **Goal** -- one sentence
- **Reference** -- for ports: what file(s) are being ported, with file paths
  and line counts. For new features: existing modules that set the convention
  or patterns to follow.
- **Destination** -- target file paths
- **Design decisions** -- for ports: every adaptation from the original,
  with rationale. For new features: key decisions with rationale, in a table.
- **Public API** -- code examples showing how the new module is used
- **Integration points** -- how this layer connects to existing code (or future
  layers)
- **Files created** -- table with file path, estimated lines, action
- **Files modified** -- table with file path and specific changes
- **Acceptance criteria** -- numbered, testable, specific

### Writing rules

1. **Modifications must be safe.** Any layer may modify existing files as
   long as the change is backward-compatible: new classes with defaults,
   new config fields, new exports, additive docstring changes. Refactoring
   or breaking changes to existing code are restricted to LN only. The test
   for safety: "does every existing test still pass after this layer?"
2. **Prefer direct implementation over abstraction.** Write the code that
   solves the problem rather than adding adapter layers or indirection.
3. **Show actual code.** Every design must include the actual function
   signatures, type definitions (e.g., dataclasses), and import paths
   that will be used. Not pseudocode.
4. **Specify import paths exactly.** Write `from src.core.graph import ...`
   not `import the graph module`.
5. **Address public exports** in each layer (e.g., `__init__.py`,
   `index.ts`).
6. **Co-locate prerequisite changes.** If a layer depends on a config
   class or helper function, add those changes in the same layer document
   under "Files modified" -- do not defer them to a later layer. The
   overview's dependency order must reflect these intra-layer
   prerequisites.
7. **Split layers at verifiability boundaries.** A layer should be the
   smallest unit that can be implemented and verified independently: its
   acceptance criteria must be runnable without implementing a later layer.
   If two concerns share the same acceptance criteria, merge them. If one
   can be tested before the other exists, they can be separate layers.

## Phase 3: Review

After writing all designs, run a consistency review:

Launch a subagent -- if your environment supports one -- that reads ALL
of this feature's design documents and ALL referenced source files. If
no subagent is available, re-read ALL of them yourself in a dedicated
pass, checking against the files, not from memory. Check for:

1. **Import path correctness** -- do proposed imports work given directory
   structure?
2. **API consistency** -- do designs reference each other's APIs correctly?
3. **Backward compatibility** -- will changes break existing behavior?
4. **Missing pieces** -- anything needed for implementation not covered?
5. **Contradictions** -- do designs contradict each other?
6. **Public exports** -- are new modules properly exported and importable?
7. **Undefined references** -- are all function/class names used in code
   snippets actually defined somewhere, and do cited files and symbols
   still exist as described?
8. **Cross-layer test dependencies** -- if a layer introduces test-only
   mechanisms (fixtures, spies, context variables), verify that downstream
   layers can access them through nested call chains without adding test
   parameters to production APIs. Check every layer that calls a lower
   layer's instrumented functions.

### Issue severity levels

| Level | Meaning |
|-------|---------|
| HIGH | Will cause runtime error or incorrect behavior |
| MEDIUM | Will cause import failure, type error, or test failure |
| LOW | Missing code snippets, implicit knowledge not written down, style inconsistency, documentation gap |

### Fix all issues before proceeding to implementation.

LOW issues are often cheaper to fix in the design than to discover
during implementation. A missing import path or an underspecified
config change that seems obvious now won't be obvious to the
implementer -- or to you in three days.

After fixing, re-verify that changes to one layer document don't
invalidate references in others. This is a targeted sanity check
on cross-document references, not a full re-review.

## Phase 4: Implement

Implement layers in dependency order. For each layer:

1. Read the design document
2. Implement the changes described
3. Run the repo's lint and typecheck on changed files -- use the commands
   the repo itself runs (AGENTS.md/CLAUDE.md, Makefile, package.json
   scripts, or CI config; e.g., `ruff` and `pyright` in a Python repo)
4. Write/run tests for the layer
5. Run the existing test suite -- every existing test must still pass
   (rule 1's safety test)
6. Verify acceptance criteria from the design
7. Commit the layer (message references the layer number and feature
   slug) -- or stage and report if the project's commit flow is
   user-owned
8. Only then move to the next layer

### Implementation checklist (per layer)

- [ ] Files created match design
- [ ] Files modified match design
- [ ] Public exports updated
- [ ] Repo lint passes
- [ ] Typecheck passes
- [ ] Tests written and passing
- [ ] Existing test suite still passes
- [ ] Acceptance criteria verified
- [ ] Layer committed (or handed off)

### After all layers

- Run the repo's full test suite
- Run the repo's full lint
- Run the repo's full typecheck
- Verify no regressions in existing tests

# Horizon — step-by-step build checklist

**Status:** Concept revised (version 1.2; concept re-review of the v1.2 edits pending). No Horizon application code exists. Implementation audit passes: **0/2**.

## How to use this checklist

After a step is verified, change `- [ ] Step` to `- [x] ~~Step~~` and append a short evidence note with the exact artifact, test, and date. Do not strike through an item merely because work started. Immediately after each verified Horizon step, show this complete checklist with that step struck through, dated evidence and the clean-audit count. Audit errors, bugs, gaps, preservation and improvements before marking it complete. An issue discovered during either clean review resets the consecutive clean-pass count to zero. Do not claim the application is ready before both clean implementation reviews and all required checks have passed. When a task is delegated to a worker, independently verify the deliverable; no worker output is merged solely because it reports its own tests passed.

## 0. Concept and directive

- [x] ~~01. Write one Horizon concept combining project-aware analysis, isolated observation, editing, and building.~~ Evidence: `Horizon-Complete-Concept-Revised.md`, version 1.2 (snippet feature added; version label unified with this checklist).
- [x] ~~02. Audit the concept and record design findings E1–E12.~~ Evidence: `Horizon-Audit-Decision-Checklist.md`; E1–E12 are restated in `Horizon-Complete-Concept-Revised.md` Section 22 so this two-file set is self-contained.
- [x] ~~03. Revise the concept to address E1–E12 and select low-cost improvements.~~ Evidence: `Horizon-Complete-Concept-Revised.md` version 1.2, sections 3–22 revised per E1–E12; two concept coverage reviews of version 1.1 plus Review pass 3 on the version 1.2 edits. This does not verify software. Fresh concept review of version 1.2 pending.
- [x] ~~04. Reconnect Pal-chay, reread the laptop's current `100%Ready.md`, and compare its bytes with the retrieved 32-line baseline.~~ Evidence (2026-12-30): the original SHA-256 `60318c6844db47637d8ecfd07a0b72957cfae5c280fb8c18128ae8ac5ef2ba8a` matched the retrieved 32-line prefix exactly.
- [x] ~~05. Create `~/Desktop/Horizon` with README, project directive, concept, checklist, setup script and planned subfolders.~~ Evidence (2026-12-30): script executed on Pal-chay; directory listing and file SHA-256 verification recorded. This created a project directive copy and did not change the original in Downloads.
- [ ] 06. Apply the approved review-gate amendment to the laptop directive, preserving any intervening changes. **Pass:** content reread, diff reviewed, and file hash recorded. The separate `100%Ready-Horizon-Proposed.md` is only a proposal until then.

## A. Freeze requirements and architecture

- [ ] 07. Confirm target Ubuntu, Python, Bash, available disk/RAM, VM support and interpreter versions. **Pass:** measured host inventory, no assumed capability.
- [ ] 08. Agree on first-release scope, project-size limits, analysis goals, exact evidence retention, local permissions, encryption, backup and export policy. **Pass:** written acceptance contract.
- [ ] 09. Choose and document the lean standalone UI implementation, local storage, VM technology, and parser libraries (for example Tree-sitter grammars) with license review. **Pass:** component decision record with maintenance, licensing and resource tradeoffs.
- [ ] 10. Define supported and unsupported language features, source/observation/inference/unknown labels, severity, and partial-run semantics. **Pass:** versioned definitions with example fixtures.
- [ ] 11. Specify report schema, evidence IDs, byte and line spans, hashes, source snapshot identity and API versions. **Pass:** schema validation against sample records.
- [ ] 12. Assemble independently annotated harmless Python/Bash fixtures, including malformed, dynamic and large inputs. **Pass:** expected claims and unknowns reviewed before implementation.
- [ ] 13. Measure baseline idle energy, RAM, CPU, disk I/O and startup on Pal-chay; set Quick/Thorough/Lab budgets. **Pass:** reproducible method and measured numbers.

## B. Trustworthy inspection core

- [ ] 14. Implement read-only intake, copy-and-hash immutable snapshots, changed-source detection and scoped path inventory. **Pass:** source unchanged, symlink escape and mid-copy changes detected.
- [ ] 15. Handle encodings, BOM, newline styles, archives, unreadable paths and special files. **Pass:** exact bytes retained; every exclusion/error recorded.
- [ ] 16. Implement bounded Python parsing with AST, valid-input tokenization, symbols and error recovery; distinguish parse from compile validity. **Pass:** supported fixtures map to exact spans, hostile nesting terminates safely.
- [ ] 17. Implement Bash parser with dialect, quoting, here-documents, substitutions, traps, redirections and pipeline semantics. **Pass:** fixture spans and unresolved expressions match annotations.
- [ ] 18. Build versioned intermediate representation and line classifications including unresolved cards. **Pass:** every authorized source line classified and linked to raw evidence.
- [ ] 19. Add scopes, call/control graphs, conditional reachability and source-to-effect rules. **Pass:** annotated fixtures distinguish possible effects from observed events.
- [ ] 20. Implement bounded decoding and indirection tracing without executing analyzed code. **Pass:** exact derivations and unknowns correctly reported.
- [ ] 21. Stream inspect results to disk with checksummed chunks, recovery states and a final manifest. **Pass:** crash and corruption tests never yield a false complete report.

## C. Project-wide analysis and editor

- [ ] 22. Resolve in-scope imports and `source` links, record missing and dynamic dependencies and cycles. **Pass:** cross-file fixtures report correct edges and unknowns.
- [ ] 23. Implement bounded data flow, external program boundaries and optional installed-tool adapters. **Pass:** source-to-sink traces, tool versions, unsupported coverage and disagreements visible.
- [ ] 24. Implement disk-backed indexes, cache keys and conservative invalidation for unknown dependencies. **Pass:** changes cannot silently display stale claims.
- [ ] 25. Build deterministic evidence-backed explanations and optional local/consented AI phrasing. **Pass:** unsupported assertions rejected; script text never becomes instructions.
- [ ] 26. Build a draft editor with manual changes, proposed patches, syntax checks and old/new effect comparisons. **Pass:** no edit touches original until a reviewed save.
- [ ] 27. Implement single-file save with hash conflict detection and ownership, permissions, xattr, symlink, encoding and newline preservation. **Pass:** conflict and recovery fixtures pass.
- [ ] 28. Implement recoverable multi-file saves with staging, journal, interruption recovery and undo. **Pass:** crash between file replacements is detected and recovered or marked partial.

## D. Script builder

- [ ] 29. Build a local personal snippet library: save selected code, title/tag/search, exact preview, copy, version, import/export and confirmed deletion. **Pass:** source bytes and indentation preserved; no automatic collection, execution or network sync.
- [ ] 30. Add **Insert into draft** and user-selected snippets in the builder. **Pass:** insertion point, dependencies and diff are reviewed; static analysis reruns; saving requires the normal approval.
- [ ] 31. Implement goal interview, constraints, input/output contract, side-effect and background-process preview, and explicit prohibition of hidden telemetry or unrequested communication. **Pass:** unresolved requirements surface before generation.
- [ ] 32. Generate a draft project tree with a categorized top Controller, only lowercase true/false user-facing Boolean values, typed other settings, beginner-readable names and explanatory function/branch/side-effect comments, error handling, run instructions and meaningful tests. **Pass:** every proposed file/path and operation is visible before saving.
- [ ] 33. Analyze generated code with Horizon, validate syntax and show exact diffs before approval. **Pass:** no added network, credentials or elevated action without a visible requirement.
- [ ] 34. Verify builder output against acceptance fixtures; distinguish created tests from executed tests. **Pass:** report lists actual test results and limitations.

## E. Approved isolated observation lab

- [ ] 35. Threat-model guest escape, host paths, credentials, network, resource exhaustion and trace gaps. **Pass:** documented blocked/simulated/observed policy.
- [ ] 36. Provision pinned disposable VM, guest-only fixtures, no host home mount, no real credentials and network disabled by default. **Pass:** isolation tests on target host.
- [ ] 37. Implement manifest preview and explicit approval for each exact source hash, inputs, limits and guest configuration. **Pass:** altered manifest requires new approval; drop never executes.
- [ ] 38. Trace process, file, network, stdout/stderr and failures through constrained host/guest channels. **Pass:** integrity checks and coverage matrix for tracer blind spots.
- [ ] 39. Correlate observations to source when defensible and mark unknown-line events; compare separately approved scenarios. **Pass:** no observed/inferred confusion in fixtures.
- [ ] 40. Test guest crash, timeout, denied network, resource exhaustion, trace failure and teardown. **Pass:** execution disables on isolation failure and partial evidence remains marked.

## F. UI, performance and release

- [ ] 41. Build source, functions, flows, effects, options, edit, lab, unknowns, snippets and reports screens. **Pass:** exact evidence links, searchable records and virtualized large lists.
- [ ] 42. Add keyboard navigation, screen-reader progress/errors, non-color labels and text alternative for graphs. **Pass:** manual accessibility checks with fixtures.
- [ ] 43. Run privacy and resource benchmarks in Quick, Thorough and Lab modes; tune only with measured evidence. **Pass:** caps, baseline deltas and coverage impact reported.
- [ ] 44. Run full functional, builder, editor, snippet and VM verification matrix, including Boolean input rejection, comment accuracy, configuration visibility and absence of covert communications; resolve all required failures. **Pass:** actual commands, fixtures and results recorded.
- [ ] 45. Run full clean implementation review 1 for errors, bugs, gaps, improvements, privacy, preservation and evidence. **Pass:** zero unresolved required issues; record reviewer, date and results.
- [ ] 46. Run a second consecutive full clean implementation review against final artifacts. **Pass:** zero unresolved required issues; any issue resets the count to 0/2.
- [ ] 47. Package runnable deliverable, usage instructions, rollback and verified limitations. **Pass:** installation, first scan, edit/build and approved Lab walkthrough tested on supported host.

**Next uncompleted step:** 06. This checklist records the plan; it does not claim that Horizon software has been built.

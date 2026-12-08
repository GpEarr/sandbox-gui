## Spec-driven

Configuration of the spec-driven plugin. Its skills and its milestone workflow read it, in Claude Code and in GitHub Copilot alike.

- **Spec files:** `docs/spec.md` (ids `R<n>`, criteria `R<n>.AC<m>`)
- **Spec language:** Italian
- **Work branch:** `develop`
- **Checks, in order:** `pnpm lint`; `pnpm typecheck`; `pnpm test`; `cargo fmt --manifest-path src-tauri/Cargo.toml --all --check`; `cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings`; `cargo test --manifest-path src-tauri/Cargo.toml`
- **Test marker:** TypeScript (Vitest): the id at the start of the test name, `test("<id>: …")` or `it("<id>: …")`; Rust: a line `// AC: <id>` right above `#[test]`
- **Tests live in:** `src/` (Vitest, `*.test.ts` / `*.test.tsx`), `src-tauri/src/` (`#[cfg(test)]` modules), `src-tauri/tests/`
- **Board:** GitHub Projects, owner `GpEarr`, title `sandbox-gui`, template `Scrum board template` of `GpEarr`
- **Existing board format:** managed

### Rules
- Writing or changing a requirement: use the `spec-ears` skill, which then runs `spec-board`.
- Implementing a requirement: always through the saved workflow `spec-driven:milestone`, with `args: {task: "<id>: <what to build>", context?, complex?}`, one requirement or part per run, never by hand in the main session. The owner of this repository asks for it and authorises running it without asking again. The only exceptions are a typo, a change to docs or tooling, a fix of one or two lines, or the user saying in words not to use it.
- Agents without workflows (GitHub Copilot) implement one requirement at a time by following the workflow's phases in order:
  1. **Design:** the criteria, the steps, the tests, the risks.
  2. **Implement.**
  3. **Test:** one test or more per criterion, each with the test marker, then run the checks until they pass.
  4. **Review:** read the diff against every criterion.

  Then report which criteria are met. The commit rules below are the same.
- The workflow commits nothing. When it returns:
  1. Read `ready`, `criteria_met`, `failures`, `untested`, `blocking`.
  2. Read the diff and run the checks.
  3. If it is ready, commit on the work branch, naming the requirement in the message.
  4. Update the board as `spec-board` says.

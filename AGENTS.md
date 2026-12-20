# Mandatory Ingengo Flutter instructions

Before editing anything in `nexcoderw/ingengo-app`, read [Git and PR rules](.agents/git.md)
and [security rules](.agents/security.md). Apply them to every change, including documentation,
rule updates and review fixes. Do not rely on automatic discovery.

1. Inspect local status, tracking branch, unpushed work and relevant files. Give the
   pre-edit branch report required by the Git rules. Preserve unrelated work. Stay in
   this repository unless the user explicitly expands the scope.
2. Before changing code read [folder structure](.agents/folder-structure.md),
   [coding standards](.agents/coding-standards.md) and [testing](.agents/testing.md).
   Read [environment configuration](.agents/environment.md) for configuration, networking
   or platform changes. Keep feature ownership intact and remove obsolete references,
   routes, tests, dependencies and platform settings when removing a feature.
3. Agents may inspect, edit in scope and review diffs using read-only Git. Humans run
   installs, code generation, formatting, analysis, tests, builds, apps, emulators,
   containers, CI, signing, releases and all Git writes. Never invoke these indirectly
   or edit lockfiles by hand. Never read, print, modify or commit real environment files.
4. Review the final diff against the applicable rules. Report gaps, assumptions and
   actual checks. Provide exact human commands, one commit per file and the full PR
   handoff directly in the response. Pending verification requires a draft.

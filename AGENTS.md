# Ahiru-TPM

Ahiru-TPM is a Rust 2024 CLI and drop-in replacement for the Tmux Plugin Manager (TPM). Preserve compatibility with existing tmux configurations when changing plugin discovery, loading or key bindings.

## Working on the code

- Define CLI options in `src/args.rs`. Follow dispatch from `src/main.rs` through `src/cmd.rs` to the operation in `src/plugins/`. Keep tmux interaction in `src/tmux.rs` and bindings in `src/key_bindings.rs`.
- For configuration changes, check `src/tmux_config_parser.rs` alongside `src/tmux-config.pest` and `src/source-path.pest`. Plugin specifications have a separate grammar and parser in `src/spec.pest` and `src/spec.rs`. Update parser tests alongside syntax changes.
- `flake.nix` exposes per-system packages and development shells. Keep `overlays.default` and `overlays.ahiru-tpm` outside the system loop; both select the host platform's CLI package. Keep Pest grammars in the Crane source filter. `shell.nix` also reads the pinned inputs from `flake.lock` for standalone use.
- Use `anyhow::Context` and `?` to identify the failing file, plugin or operation. Keep `README.md` examples aligned with user-visible CLI and configuration changes.

## Development and verification

- Use `nix develop` for the development shell. Build with `cargo build --locked`.
- Run focused tests with `cargo test --locked <filter>`. Use `cargo fmt -- --check` for formatting and `cargo clippy --locked --all-targets --all-features` for linting.
- For Nix changes, run `nix flake check` and `nix build --no-link`. While deprecated `overlays.<system>` sets are supported, expect the overlay type error from `nix flake check`. Verify both overlay names with and without the system component; only the legacy paths should warn.
- Follow `src/plugins/AGENTS.md` for safe manual integration checks.

## Commit workflow

- Commit locally as you work unless explicitly asked not to. Each commit should be the smallest complete, working change, including necessary caller, test and documentation updates. Keep unrelated changes out, even within a file. Ask if you cannot isolate your work safely.
- Verify the combined result at the end of the run. Several commits can share one verification pass; do not repeat checks just to create each commit. After corrections, rerun the affected checks.
- Prefer correcting the commit that introduced a problem, especially a broken build, if later commits can retain their substance. Resolving rebase conflicts is fine. If later changes would need substantial rework, make a separate fix commit instead.
- Prefer a separate fix commit for a newly discovered edge case in otherwise working code so the history explains the bug and its fix.
- You may amend or rebase your own unpublished commits from this run. Ask before rewriting any other history or pushing.

### Commit messages

This project uses Emoji-Log: `EMOJI TYPE: Message`. Write the message in the imperative to say what the commit changes. For `FIX`, you may instead describe the bug it fixes.

Aim for a subject of at most 72 characters. Separate an optional description from the subject with one blank line. Use prose paragraphs, bullet lists or both.

| Emoji | Type     | Use case                            |
| ----- | -------- | ----------------------------------- |
| 📦    | NEW      | New functionality                   |
| 👌    | IMPROVE  | Enhancements, refactoring           |
| 🐛    | FIX      | Bug fixes                           |
| 📖    | DOC      | Documentation (README, inline docs) |
| 🚀    | RELEASE  | Version releases                    |
| 🤖    | TEST     | Testing changes                     |
| ‼️    | BREAKING | Breaking changes                    |

Examples:

- `📦 NEW: Add CSV export for search results`
- `👌 IMPROVE: Stream CSV exports to reduce memory usage`
- `🐛 FIX: Preserve leading zeros when importing postal codes`
- `🐛 FIX: Missing headers in empty CSV exports`


---

# DOX framework

- DOX is highly performant AGENTS.md hierarchy installed here
- Agent must follow DOX instructions across any edits

## Core Contract

- AGENTS.md files are binding work contracts for their subtrees
- Work products, source materials, instructions, records, assets, and durable docs must stay understandable from the nearest applicable AGENTS.md plus every parent AGENTS.md above it

## Read Before Editing

1. Read the root AGENTS.md
2. Identify every file or folder you expect to touch
3. Walk from the repository root to each target path
4. Read every AGENTS.md found along each route
5. If a parent AGENTS.md lists a child AGENTS.md whose scope contains the path, read that child and continue from there
6. Use the nearest AGENTS.md as the local contract and parent docs for repo-wide rules
7. If docs conflict, the closer doc controls local work details, but no child doc may weaken DOX

Do not rely on memory. Re-read the applicable DOX chain in the current session before editing.

## Update After Editing

Every meaningful change requires a DOX pass before the task is done.

Update the closest owning AGENTS.md when a change affects:

- purpose, scope, ownership, or responsibilities
- durable structure, contracts, workflows, or operating rules
- required inputs, outputs, permissions, constraints, side effects, or artifacts
- user preferences about behavior, communication, process, organization, or quality
- AGENTS.md creation, deletion, move, rename, or index contents

Update parent docs when parent-level structure, ownership, workflow, or child index changes. Update child docs when parent changes alter local rules. Remove stale or contradictory text immediately. Small edits that do not change behavior or contracts may leave docs unchanged, but the DOX pass still must happen.

## Hierarchy

- Root AGENTS.md is the DOX rail: project-wide instructions, global preferences, durable workflow rules, and the top-level Child DOX Index
- Child AGENTS.md files own domain-specific instructions and their own Child DOX Index
- Each parent explains what its direct children cover and what stays owned by the parent
- The closer a doc is to the work, the more specific and practical it must be

## Child Doc Shape

- Create a child AGENTS.md when a folder becomes a durable boundary with its own purpose, rules, responsibilities, workflow, materials, or quality standards
- Work Guidance must reflect the current standards of the project or user instructions; if there are no specific standards or instructions yet, leave it empty
- Verification must reflect an existing check; if no verification framework exists yet, leave it empty and update it when one exists

Default section order:
- Purpose
- Ownership
- Local Contracts
- Work Guidance
- Verification
- Child DOX Index

## Style

- Keep docs concise, current, and operational
- Document stable contracts, not diary entries
- Put broad rules in parent docs and concrete details in child docs
- Prefer direct bullets with explicit names
- Do not duplicate rules across many files unless each scope needs a local version
- Delete stale notes instead of explaining history
- Trim obvious statements, repeated rules, misplaced detail, and warnings for risks that no longer exist

## Closeout

1. Re-check changed paths against the DOX chain
2. Update nearest owning docs and any affected parents or children
3. Refresh every affected Child DOX Index
4. Remove stale or contradictory text
5. Run existing verification when relevant
6. Report any docs intentionally left unchanged and why

## User Preferences

When the user requests a durable behavior change, record it here or in the relevant child AGENTS.md

## Child DOX Index

The root owns CLI dispatch, parsing, tmux integration, packaging and project tooling.

- `src/plugins/AGENTS.md`: plugin discovery, lifecycle and isolated integration checks.
- `.github/AGENTS.md`: issue mirroring workflow and its Python scripts.

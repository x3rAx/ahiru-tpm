# Ahiru-TPM

Ahiru-TPM is a Rust 2024 CLI and drop-in replacement for the Tmux Plugin Manager (TPM). Preserve compatibility with existing tmux configurations when changing plugin discovery, loading or key bindings.

## Working on the code

- Define CLI options in `src/args.rs`. Follow dispatch from `src/main.rs` through `src/cmd.rs` to the operation in `src/plugins/`. Keep tmux interaction in `src/tmux.rs` and bindings in `src/key_bindings.rs`.
- For configuration changes, check `src/tmux_config_parser.rs` alongside `src/tmux-config.pest` and `src/source-path.pest`. Plugin specifications have a separate grammar and parser in `src/spec.pest` and `src/spec.rs`. Update parser tests alongside syntax changes.
- `src/plugins/mod.rs` follows sourced configs, combines legacy `@tpm_plugins` entries with `@plugin` directives and rejects duplicate plugin names. Preserve load order: sequential plugins run in configuration order before parallel plugins.
- Use `anyhow::Context` and `?` to identify the failing file, plugin or operation. Keep `README.md` examples aligned with user-visible CLI and configuration changes.

## Development and verification

- Use `nix develop` for the development shell. Build with `cargo build --locked`.
- Run focused tests with `cargo test --locked <filter>`. Use `cargo fmt -- --check` for formatting and `cargo clippy --locked --all-targets --all-features` for linting.
- For manual integration checks, use an isolated tmux server, temporary configuration and a disposable plugin directory. `clean` and `sync` can recursively delete unconfigured directories, and loading runs executable `.tmux` scripts.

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

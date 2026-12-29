# Purpose

Manage plugin discovery, installation, updates, cleanup and loading.

## Ownership

`mod.rs` resolves configured plugins. The operation modules implement CLI actions; `action_result.rs` captures command results. The parent `src/` owns parsing and tmux integration.

## Local Contracts

- Follow sourced configs and combine legacy `@tpm_plugins` entries with `@plugin` directives. Reject duplicate plugin names.
- Load sequential plugins in configuration order before parallel plugins. Keep `sync` ordered: install, clean, then update.

## Work Guidance

Use an isolated tmux server, temporary configuration and disposable plugin directory. `clean` and `sync` can recursively delete directories; loading runs executable `.tmux` scripts.

## Verification

Run `cargo test --locked spec::` for specification changes. Exercise affected actions only in the isolated environment.

## Child DOX Index

No child scopes.

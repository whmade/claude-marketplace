# Changelog

Notable changes to the plugins in this marketplace, especially breaking ones, newest first.
The plugins are unversioned: their version is the commit SHA, and every commit on `main` reaches consumers on their next session.
Nothing is staged for a release, so there is no "unreleased" section - every entry below is already live.
Entries are append-only: once one lands it is never edited or deleted, and a change that supersedes an earlier one is added as a new entry, so the log keeps showing what consumers already ran.

## Add the `delete-comment` skill

`workflows` gains `/workflows:delete-comment`, distilled from the copies in cssh-rs, gerrit-pr and git-foo.
It works a repo's comment ratchet down: it sorts each comment the baseline still allows into tautology, stale, excuse or decision record, moves what an excuse or a decision record holds into an issue or an ADR, deletes the comments and lowers the baseline.
A repo describes its ratchet in a `Comments` section of `AGENTS.md`/`CLAUDE.md`; without a ratchet the skill stops.

## Add the `rust-analyzer-lsp` plugin

A second plugin, `rust-analyzer-lsp`, runs `rust-analyzer` for `.rs` files with `checkOnSave: false` and `cargo.targetDir: true`, so the server never runs `cargo check` after an agent's edit and never holds the build lock the agent's own cargo commands need.
It ships no skills; the structural validator now accepts a plugin that declares `lspServers` instead, and checks each server's `command` and `extensionToLanguage`.

## Challenge every character of commit messages and PR descriptions

`scrutinize` now holds the commit message and PR title and body to the same challenge-every-character bar as code: it cuts body text that explains neither why nor how the change was verified, and its Definition of done names the cuts as evidence.

## Enforce the Definition of done with a Stop-hook verifier

Enforcing the Definition of done no longer relies on the model self-tracking with a task tool (which newer models can lack or decline).
`scrutinize` now registers a `Stop`-hook verifier in its frontmatter: an independent `agent`-type hook re-derives each done-item from `git`/`gh` state when the turn ends and blocks completion when one does not hold.
`commit` and `github-pr` reframe their Definition of done as evidence-showing self-verification.
This supersedes the Task-tools tracking below and removes the `CLAUDE_CODE_ENABLE_TODO_TOOLS` requirement.
Note: the hook is `once: true`, so it checks a single stop; and it runs under the session's own tool permissions and cannot prompt for more, so a session that does not already allow `git`/`gh` reads leaves it judging from the transcript alone.

## Track the Definition of done with the Task tools

The skills track their Definition-of-done checklist with Claude Code's Task tools (`TaskCreate`/`TaskUpdate`/`TaskList`) instead of the legacy `TodoWrite`.
On Opus 4.8, Sonnet 5, Fable 5, and later these tools are opt-in: without `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` in `.claude/settings.json` the session has no task tool and the skills cannot build their checklist.

## Add the `workflows` plugin

- Three skills distilled from the copies that had drifted across `whme/` and `whmade/` repos:
  - `commit` - repo-aware commit messages with the mandatory `Co-authored-by` trailer.
  - `github-pr` - create or update PRs and reply-then-resolve every comment.
  - `scrutinize` - self-review pass over a PR, commit, range, or working changes, with a Definition of done.
- Conventions contract: skills read `## Code style`, `## Testing`, `## Commit conventions`, and `## Pull requests` from a consuming repo's `AGENTS.md`/`CLAUDE.md`, falling back to auto-detected defaults.
- MIT license, with `license` fields in the manifests and an `SPDX-License-Identifier` header in each skill so it travels with copied-out files.

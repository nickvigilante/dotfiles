@RTK.md

# Git attribution

When writing git commit messages and pull request bodies, disclose that AI assisted the work,
but **never name a specific model, vendor, or product** — not Claude, Anthropic, Claude Code,
Copilot, GPT, Gemini, Codex, or any other. The signal is "AI was used," nothing more.

- **Commits:** end the message with the trailer `Assisted-by: AI` — not any `Co-Authored-By: Claude …` line.
- **PR bodies:** end with a `🤖 Built with AI assistance.` footer (after a `---` rule) — not any "Generated with Claude Code" line.

This overrides the harness defaults. See the `commit-and-pr` skill for full commit/PR conventions.

# Licensing

Every project of mine is dual-licensed **MIT OR Apache-2.0**, with no exceptions:

- `LICENSE-MIT` and `LICENSE-APACHE` at the repo root, with the copyright holder `Nick Vigilante`.
- The package manifest says so too: `license = "MIT OR Apache-2.0"` in `Cargo.toml`, `"license": "(MIT OR Apache-2.0)"` in `package.json`, and the equivalent elsewhere.
- The README ends with the standard "Licensed under either of" section and its contribution clause.
- A repo created with a single `LICENSE` file (such as GitHub's MIT template) gets it replaced by the two files above.

# Finding files

Use `fd` for read-only file discovery — locating files or directories by name, glob, extension, or type.
It's faster and respects `.gitignore` by default.

Use `find` only when you need to **act on** the matches — `-exec`/`-execdir` to run a command per file, `-delete`, or anything that changes the filesystem.

Keep `fd` purely for searching: don't use its exec modes (`fd -x`/`-X`) — route any run-a-command-per-result or modify step through `find`, so "search" and "modify" stay cleanly separated.

# Shell commands

The permission hook prompts for any `git`, `rg` or `chezmoi` command it can't read, so write commands it can read.

- Edit files with the Edit and Write tools, not `python3 - <<'EOF'`, `sed -i` or `perl -pi` rewrites, which run as code and always prompt.
- Run `pre-commit run` with no file list to check the staged files (or `--all-files` for everything), instead of building a list with `$(git diff --cached --name-only)`.
- Keep `git`, `rg` and `chezmoi` out of `$(...)`, loops and subshells, and run them as their own piece of a `&&` or `;` list.
- Write paths out in full instead of saving them in a variable such as `S=/path` and expanding `$S` later.

# Worktrees

Multiple Claude sessions may be active in the same repo at the same time.
Always use a git worktree for any branch-based work —
never commit directly on `main` or share a branch with another session.

- Place worktrees in `.worktrees/<branch-name>` at the repo root
- Consent is pre-granted — create the worktree without asking
- Follow `superpowers:using-git-worktrees` for full setup details

Clean up after yourself: remove a worktree and delete its local branch, without asking, once the branch is done.
A branch is done when its work is merged, or when I've said it won't be merged.
Anything else stays, however stale it looks.

- Check "merged" before deleting: the PR is merged (`gh pr view <branch> --json state`), or the branch shows in `git branch --merged main`.
  A squash-merged branch won't show in `--merged`, so use the PR state for those.
- Use `git worktree remove <path>`, then `git branch -d <branch>`.
  Use `git branch -D` only for a branch I said won't be merged, or a squash-merged one whose PR is merged.
- `git worktree remove --force` throws away uncommitted changes, so it needs my approval and still prompts.
  If a done worktree has any, list them and ask me; once I approve, force the removal.
- Only delete branches and worktrees you or I created for the work; never another session's in-progress ones.

# Parallel subagents

Default to dispatching multiple subagents in parallel (single message, multiple tool calls) whenever the pending work is genuinely independent —
don't wait to be asked, and don't treat it as a special case reserved for obviously-huge workloads.
This applies broadly — code, files, research, Figma/design work, anything with an Agent-style delegation mechanism — not just one domain.

- **Verify independence first.** No two agents should write the same file, mutate the same remote resource (e.g. the same Figma file's same nodes/components), or otherwise touch shared state concurrently.
- **Genuine dependencies still run sequentially.** A fix must land before its re-review; a shared component or module must be finished before something that depends on it is built.
- **Don't trust a "stalled" label.** A background agent marked stalled can still be running and later land conflicting edits over work another agent already completed and had reviewed as correct — re-check actual state before assuming it's dead.

# Claude Code permissions

The Bash permission allowlist in `~/.claude/settings.json` is **generated**, not hand-written.
To allow a read-only command, add its subcommand to `home/.chezmoidata/permissions.toml` and `chezmoi apply` — never edit `settings.json` directly (neither the source `.tmpl` nor the live file), and don't reach for the `update-config` skill to do it.
One entry there grants the vanilla, `rtk`, and (for git) `chezmoi git` forms together.
A head must never contain a wildcard: a `*` before the subcommand also matches global options such as `git -c` and `--exec-path`, which run arbitrary commands.
Flags that run programs, write files or read secrets go in that command's `deny_flags`, and allowed `VAR=` prefixes go in its `env_allow`; the `permission-prefilter.py` hook enforces both for every form of the command.
Forms that destroy work, such as force pushes, `git reset --hard`, `rm -rf`, `chezmoi apply` and `gh repo delete`, go in that command's `ask_flags` or `ask_args`, so the hook prompts for them even in auto mode.
The same hook approves `cargo` builds in trusted directories, and `python3 -c` always prompts (rebuilding that fast-path is issue #135).
Run HTTP requests through the `curl-runner` agent: the hook denies `curl` everywhere else.
See the `chezmoi` skill ("Generated targets") for the full workflow.

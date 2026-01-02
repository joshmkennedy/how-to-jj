# Jujutsu (jj) Cheatsheet & Learning Guide

A Git-compatible version control system designed for simplicity and powerful history rewriting.

---

## Installation

```bash
brew install jj                      # macOS
cargo install jj                     # From source
jj util completion bash >> ~/.bashrc # Shell completion
jj config edit --user                # Configure user
```

---

## Core Concepts

| Concept | Description |
|---------|-------------|
| **No staging area** | Working copy is always "live" — no `git add` needed |
| **Change IDs** | 8-char IDs like `zyxwvuts` that track a commit's evolution |
| **Commit IDs** | SHA-like hashes that are immutable snapshots |
| **`@`** | Symbol for the current working-copy commit |
| **Bookmarks** | jj's equivalent of Git branches |
| **Revsets** | Query language for selecting revisions (e.g., `@`, `@-`, `main`) |

---

## Essential Daily Commands

| Command | Description |
|---------|-------------|
| `jj st` | Show working copy state (alias: `jj status`) |
| `jj log` | View commit history |
| `jj log -p` | Show patches in log output |
| `jj log -r 'main..@'` | Show commits between main and current |
| `jj diff` | Show uncommitted changes |
| `jj diff -r @-` | Compare with parent commit |
| `jj new` | Create new empty commit (moves `@`) |
| `jj commit -m "msg"` | Describe working copy and create new commit |
| `jj describe -m "msg"` | Edit commit message of `@` |

---

## History Rewriting (jj's Superpower)

| Command | Description |
|---------|-------------|
| `jj squash` | Move all changes from `@` into parent |
| `jj squash -i` | Interactively choose what to squash |
| `jj squash -r @-` | Squash specified revision into its parent |
| `jj split` | Split commit into two (uses diff editor) |
| `jj split -i` | Interactively select changes for new commit |
| `jj absorb` | Auto-absorb changes into closest mutable ancestors |
| `jj rebase -s @ -d main` | Rebase current stack onto main |
| `jj rebase -r <rev> -d <dest>` | Rebase specific revision |
| `jj rebase -b @ -d main` | Rebase entire branch |
| `jj edit <rev>` | Move `@` to edit an existing commit |
| `jj diffedit -r <rev>` | Touch up content with diff editor |
| `jj duplicate <rev>` | Create a copy of a commit with new ID |

---

## Bookmarks (Branches)

| Command | Description |
|---------|-------------|
| `jj bookmark list` | List all bookmarks |
| `jj bookmark create myfeature` | Create bookmark at `@` |
| `jj bookmark set myfeature -r <rev>` | Set bookmark to specific revision |
| `jj bookmark move myfeature --to @-` | Move bookmark |
| `jj bookmark move -f @ -t <rev>` | Force move bookmark |
| `jj bookmark delete myfeature` | Delete bookmark (pushes deletion on next push) |
| `jj bookmark forget myfeature` | Forget local bookmark only (no remote effect) |
| `jj bookmark rename old new` | Rename a bookmark |

---

## Git Integration

| Command | Description |
|---------|-------------|
| `jj git clone <url>` | Clone Git repo into jj repo |
| `jj git init` | Initialize new jj repo with Git backing |
| `jj git init --colocate` | Use jj and Git in same directory |
| `jj git push` | Push to remote |
| `jj git push --bookmark myfeature` | Push specific bookmark |
| `jj git push --all` | Push all bookmarks |
| `jj git fetch` | Fetch from remote |
| `jj git fetch --remote origin` | Fetch from specific remote |
| `jj git export` | Export jj changes to underlying Git repo |
| `jj git import` | Import Git changes into jj |

---

## Undo & Recovery

| Command | Description |
|---------|-------------|
| `jj undo` | Undo the last operation |
| `jj redo` | Redo the most recently undone operation |
| `jj op log` | View full operation history |
| `jj op show <op-id>` | Show details of an operation |
| `jj op restore <op-id>` | Restore repo to specific operation |
| `jj abandon` | Abandon current commit (keeps description) |
| `jj restore <paths>` | Restore files from parent |
| `jj restore -r <rev> <paths>` | Restore files from specific revision |
| `jj revert -r <rev>` | Apply inverse of a revision |

---

## Common Workflows

### The Squash Workflow (Recommended)
```bash
# Make several small commits while working
jj commit -m "WIP: feature part 1"
jj commit -m "WIP: feature part 2"
jj commit -m "WIP: feature part 3"

# Clean up: combine and describe properly
jj squash -i   # Interactively combine commits
jj describe -m "feat: complete feature implementation"
```

### The Edit Workflow
```bash
# Edit an old commit
jj edit <commit-hash>

# Make changes in working copy
# ... edit files ...

# Either squash into parent or create new commit
jj commit -m "updated feature"
```

### Working with PRs
```bash
# Start from main
jj new main

# Make changes
jj commit -m "feat: my feature"

# Create bookmark for push
jj bookmark create myfeature -r @-
jj git push --bookmark myfeature
```

### Quick Branch Switching
```bash
# Switch to existing bookmark
jj new main
jj new myfeature

# Or directly edit
jj edit myfeature
```

---

## Navigation Reference

| Syntax | Description |
|--------|-------------|
| `@` | Current working copy commit |
| `@-` | Parent of working copy |
| `@--` / `@~2` | Grandparent (2 commits back) |
| `@-N` | N commits back |
| `main` | Bookmark named main |
| `@-..@` | Changes since last commit |
| `::@` | All mutable commits |
| `::main` | All commits reachable from main |

---

## jj vs Git Quick Reference

| Git Command | jj Equivalent |
|-------------|---------------|
| `git add . && git commit -m "msg"` | `jj commit -m "msg"` |
| `git checkout <branch>` | `jj new <bookmark>` or `jj edit <bookmark>` |
| `git checkout -b <branch>` | `jj bookmark create <name>` |
| `git branch -d <branch>` | `jj bookmark delete <name>` |
| `git rebase main` | `jj rebase -s @ -d main` |
| `git rebase -i HEAD~n` | `jj squash -i` / `jj split` |
| `git reset --soft HEAD~1` | `jj squash` |
| `git stash` | `jj new` (creates new commit, not lost) |
| `git log --oneline` | `jj log -r :: --no-graph` |
| `git diff` | `jj diff` |
| `git show <commit>` | `jj show <rev>` |
| `git status` | `jj st` |
| `git fetch` | `jj git fetch` |
| `git push` | `jj git push` |
| `git merge` | `jj new <rev1> <rev2>` (creates merge commit) |

---

## Configuration

Edit config file:
```bash
jj config edit --user    # User-level config
jj config edit --repo    # Repository-level config
```

Example config (`~/.config/jj/config.toml`):
```toml
[user]
email = "you@example.com"
name = "Your Name"

[ui]
relative-timestamps = true
# Customize log output
templates.log = """..."

[git]
push = true  # Auto-export on push
colocate = false

[revsets]
# Custom revset aliases
wip = "heads(::@ ~ description(exact:'(empty)'))::"

[aliases]
logwip = ["log", "-r", "wip"]
```

---

## Resolving Conflicts

```bash
# See conflicts
jj st

# List conflicted files
jj resolve --list

# Resolve with merge tool
jj resolve --tool vimdiff <file>

# Or manually edit conflict markers, then
jj squash  # Move resolution into conflicted commit
```

---

## Useful Tips

- **No staging needed**: Just edit files and `jj commit`
- **Safe history rewriting**: jj never rewrites published commits
- **Undo everything**: `jj undo` reverses any operation
- **Works with Git**: Push/pull from GitHub, GitLab, etc.
- **Auto-snapshot**: Changes are automatically saved to operation log

---

## Getting Help

```bash
jj help                      # General help
jj help -k tutorial          # Show tutorial
jj help <command>            # Command-specific help
jj help -k bookmarks         # Learn about bookmarks
jj help -k revsets           # Learn revset language
jj help -k config            # Configuration options
```

---

## Resources

- **Official Docs**: https://docs.jj-vcs.dev/
- **Tutorial**: `jj help -k tutorial`
- **Git Command Table**: https://docs.jj-vcs.dev/latest/git-command-table/
- **Steve Klabnik's Tutorial**: https://steveklabnik.github.io/jujutsu-tutorial/
- **GitHub**: https://github.com/jj-vcs/jj

---

*Last updated: January 2026*

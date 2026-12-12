# Changelog

Notable changes to Lumiere Git, newest first.

## [0.0.3] - 2026-12-12

### Fixed

- Long commit descriptions in the commit details panel now scroll instead of pushing the file list
  out of view, and long unbroken text such as URLs wraps.
- The description box in the commit composer stops growing at a set height and scrolls, so a long
  message no longer squeezes out the file lists.
- The file lists in the working changes panel scroll as a whole when the window is too short to fit
  every section.

## [0.0.2] - 2026-11-18

### Added

- Right-click a file, or a folder in tree view, to show it in the system file browser: **Reveal in
  Finder** on macOS, **Show in Explorer** on Windows, **Open in File Browser** on Linux. It works in
  the unstaged, staged, conflicted and commit details file lists. If the file no longer exists, the
  nearest existing parent folder opens instead.

## [0.0.1] - 2026-10-10

First version.

### Added

- **Commit graph**: colored branch lanes with working changes and stashes shown inline, commit
  search by message, author or SHA, and keyboard navigation.
- **Repositories**: open, clone or create repositories, and work with several at once in tabs that
  are restored on launch.
- **Staging and committing**: stage, unstage or discard whole files, hunks or selected lines. File
  lists have path and tree views with multi-selection, and commits can be amended.
- **Diffs**: hunk, inline and split views plus a full file view, with syntax highlighting and text
  encoding detection.
- **Branches and history**: create, rename, delete and check out branches, set upstream tracking,
  merge, rebase, cherry-pick, revert and reset. Merges and rebases that stop on conflicts can be
  continued or aborted.
- **Undo and redo** for commits, checkouts, merges, rebases and other common operations.
- **Stashes and tags**: create, apply, pop and drop stashes; create, push and delete tags, locally
  and on remotes.
- **Remotes**: fetch, pull (fast-forward only, merge or rebase) and push, with a Push dialog for
  choosing the branch and remote, pushing all tags, or force pushing with lease.
- **Hosting accounts**: sign in with a token to GitHub, GitLab, Bitbucket, Azure DevOps or Gitea,
  including self-hosted GitHub Enterprise, GitLab and Gitea servers, and pick a repository from your
  account when adding a remote. Tokens are stored encrypted.
- **HTTPS credentials**: an in-app prompt when a remote needs a username and password.
- **Git LFS**: fetch and pull LFS objects. Requires `git-lfs` to be installed.
- **Git setup**: finds an installed Git (2.35 or later) or lets you choose one. On Windows, the app
  can download Git and keep it up to date.
- **Built-in terminal** that opens in the repository folder.
- Dark and light themes, and zoom.
- Packaging for Linux (AppImage, deb, Flatpak), macOS (dmg) and Windows (installer, zip).

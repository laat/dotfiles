---
name: catch-up
description: Trigger when the user says "catch up" or "catch me up", or invokes /catch-up.
---

# Catch up

The user is back in an old thread of their own: a branch, a pull request, maybe a pull request
staged in galley. They want back into it fast. Decide whether the work still matters. If it does
not, wrap it up cleanly. If it does, bring it up to date and give a summary they can read in
seconds.

## Targets

The pull requests, branches and issues this thread created or worked on. In T3 Code,
`list_thread_pull_requests` and `list_thread_issues` list those linked to the thread. With none,
use the pull request for the current branch. If that is still unclear, ask.

With several pull requests, decide per pull request.

## What the trigger allows

- closing pull requests and issues this thread opened;
- one notification comment on a teammate's pull request ([step 2a](#2a-drop));
- rebasing this thread's own branch and pushing it with a lease;
- stopping processes and resources this thread started;
- settling the T3 Code thread.

It never allows merging anything, or closing, pushing to or editing someone else's pull request
or branch.

## 1. Keep or drop

Run `git fetch origin` first. Judge from live GitHub state (`galley pr view` for a staged pull
request) and the fetched default branch, not from what the thread remembers:

- Is the pull request already merged or closed?
- Is the problem still there on the default branch, or was it fixed, removed, or made moot by
  later changes?
- Has a teammate solved it (a merged fix) or got further (an open pull request further along)?
- Is it still worth the user's attention?

Drop only on clear evidence, and note it for the receipt. When it is a judgement call, keep.

## 2a. Drop

1. Close this thread's open pull requests, and the issues it opened that are now obsolete, each
   with a one-line reason (`gh pr close <pr> --comment "..."`, `gh issue close`). For a staged
   pull request, use `galley pr close s<N> --comment "..."`. If the reason is a teammate's open
   pull request, leave a shared issue open so their pull request can close it.
2. If you closed in favour of a teammate's open pull request, post one short comment on theirs:
   link ours, say it was closed in favour of theirs, and ask them to tell the user directly if
   theirs ends up not merging (the comment is posted from the user's account, so write "let me
   know"). @-mention no one but that pull request's author. Link only a published pull request;
   never write a staged one's `s#N` on GitHub.
3. Clean up what this thread started: background tasks, dev servers, watchers, tunnels, temporary
   databases and branches. Stop each only by the handle the thread recorded: a task ID with the
   harness's stop tool, a PID after checking its command line (`ps -o pid,args -p <pid>`), a
   resource by its exact name. Never by name, port or pattern: the machine is shared. Leave
   uncommitted edits, shared data and anything you cannot tie to a recorded handle, and list
   them in the receipt. In T3 Code, call `unwatch_pull_request` for each watched pull request.
4. Settle only if every close and comment succeeded and no pull request of the thread was kept.
   End with a short receipt: what was closed and why, what was cleaned up, what was left. In T3
   Code, call `t3_thread_organize` to settle this thread as the last tool call. If anything
   failed, report it and do not settle.

## 2b. Keep

1. Bring it up to date with the `leo` skill's steps, with these overrides:
   - `CLOSE`: for this thread's own pull request, go to [step 2a](#2a-drop). The trigger is the
     permission leo asks for.
   - `REWRITE`: stop before pushing, and put the smallest credible rewrite in the summary.
   - No pull request yet: rebase the branch onto the fetched base. Leave uncommitted edits
     untouched; if the checkout is dirty, work in a throwaway worktree as leo says. If the
     branch itself is checked out in a dirty checkout, you cannot move it: leave it and say it
     needs a rebase. Push with a lease only if the branch is already on the remote.
2. Galley: if the branch was staged or published through galley (a `galley` remote or
   `pushRemote`, an `s#N` number in the thread), this replaces leo's push: never `git push`.
   Commit or rebase, then run `galley pr wait` as the `galley` skill says; it pushes with a
   lease. Report what it printed, and do not start a review loop.
3. Read live checks and reviews with `~/.agents/skills/babysit/prctl status "$pr" -R
   "$owner/$repo"` (see the `babysit` skill).
4. Do not settle the thread. End with the [summary](#summary).

## Summary

One block per kept pull request, readable in about 15 seconds. No commit log, no diff
walkthrough.

- **What it is:** one sentence on the problem and why it still matters.
- **Where it stands:** pull request or issue link, what is built, whether it was rebased or needs
  rework, live CI and review state.
- **What's left:** one to three bullets of real remaining work or blockers.
- **Next step:** one concrete action or one decision for the user, your recommendation first.

Put dropped pull requests, if any, in a one-line receipt each below the blocks.

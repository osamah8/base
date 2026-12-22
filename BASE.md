# About the base

What the base is, how to start a project from it and how to change it. The rules
for working in a project are in [`README.md`](README.md).

## What this is

A template for running projects with an AI assistant: research, record
keeping and writing, where every fact has to be right and every decision is
yours. It's a set of plain-English rules, not software. They tell whoever
works on a project, a person or any AI assistant, how to file documents,
check facts, ask before deciding anything, write clearly in the GOV.UK house
style, and close each session cleanly.

I use it for my own projects, which are separate, private repositories built
on this one. There is no personal data in the base.

### Use it for your own work

You're welcome to fork it. It's agent agnostic: any assistant that can read
files and follow instructions can use it, and so can a person. It works best
with [Claude Code](https://claude.com/claude-code), which has the question UI,
temporary artifacts and independent subagents that several rules rely on.

1. Fork this repository into your own account. The fork is your copy of the
   base, and it is public, so keep personal information out of it.
2. Start each project from your copy, following "Starting a new project"
   below, with your copy's address in place of osamah8/base. A project is a
   separate private repository, never a fork.
3. Point your assistant at the project folder and say: "Read README.md and
   follow it." Say "Wind up" to end a session.
4. Change the shared rules in your copy of the base, and your projects pick
   the changes up.

### What's in it

- `README.md`: the principles and shared rules
- `BASE.md`: this file
- `AGENTS.md`: a pointer to `README.md`, for tools that look for one
- `guidance/`: the GOV.UK writing guidance, copied under the Open Government
  Licence v3.0
- `scripts/check.py`: a short Python script that checks a project's files are
  in order
- `.github/workflows/sync-base.yml`: a GitHub Action that merges updates from
  the base into each project built on it. It only touches the repository it
  runs in
- `PROJECT.md`, `TODO.md`, `sources/`, `reference/`, `inbox/`: templates each
  project makes its own

Commits are co-authored by an AI assistant (Claude), which wrote most of this
under my direction. The licence is MIT, in the base's `LICENSE` file; it
covers the base only, not the guidance or anything in a project built on it.

## Starting a new project

1. Create a private GitHub repo for the project. Don't fork the base: a fork of
   a public repo is always public.
2. Clone the base into a folder named after the project, then point it at the
   new repo. The fourth command stops anything being pushed to the public base:

   ```sh
   git clone https://github.com/osamah8/base.git <name>
   cd <name>
   git remote rename origin base
   git remote set-url --push base DISABLED
   git remote add origin https://github.com/osamah8/<name>.git
   git config merge.ours.driver true
   ```

3. Delete `LICENSE` (it covers the base only). Rewrite `PROJECT.md`,
   `TODO.md`, `sources/README.md` and `reference/README.md` for the project,
   and create the project's own folders from the suggested structure.
4. Commit, then push with `git push -u origin main`. The `-u` makes the private
   repo the default for every later push.
5. Turn on the daily sync: in the project's GitHub settings add the
   repository variable `BASE_URL` set to `https://github.com/osamah8/base.git`
   (or run `gh variable set BASE_URL --body https://github.com/osamah8/base.git`).
   The base is public, so no token is needed.

## Changing the base

- The base is public and every project built on it is private. Nothing in the
  base, its files or its commit messages may include personal information or
  anything about a particular project: no names, cases, clients, documents or
  findings. Describe a change by what it does in general terms ("check paths
  written in backticks"), never by the project it came from.
- Make shared changes in the base, never in a project. A shared file edited
  in a project is a conflict waiting to happen.
- A change that only one project needs belongs in that project's
  `PROJECT.md`.

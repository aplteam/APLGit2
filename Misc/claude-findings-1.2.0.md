# APLGit2 - findings not addressed

What is left over from the review of 2026-09-17/18, after the fixes that went in alongside it.
Everything here was confirmed by reading the source, running the expression in Dyalog 20.0, or
testing against real Git, unless it says otherwise. Line numbers are APL line numbers: the header
is line 0.

## 1. Open defects

### 1.1 `U.RunProcess` and .NET on 18.x - handled on 2026-09-18

Before 19.0 an APL thread does not run in parallel across a .NET call, and this function reads
stderr in a thread while the main line reads stdout, so output larger than a pipe buffer
deadlocks. Measured here with `git log --stat` (about 176 KB):

| Dyalog | .NET | Result |
|---|---|---|
| 18.2 | Framework 4 | works |
| 18.2 | 8.0.31 | hangs after ~3.7 KB |
| 19.0 | 8.0.31 | works |
| 20.0 | 8.0.31 | works |

`RunProcess` now decides with `useDotNet←(1=1⊃dotnet)∧(2=0⊃dotnet)∨19≤aplVersion`, checked
against real sessions: 18.2 with .NET says no, 18.2 with .NET Framework says yes, 20.0 with .NET
says yes.

* On Windows the fallback branch signals, naming `DYALOG_NETCORE=0` or 19.0 and later, because
  .NET Framework is available there anyway.
* On Linux and macOS it falls through to the `⎕SH` branch, which needs no .NET at all.

Two things to know. The suite does not cover this: a test cannot force the session it runs in
onto .NET. And when 18.x drops out of Dyalog's three-version support window - expected when 21.0
ships - the version test and this whole special case can go.

### 1.2 `OpenGitShell`: the list of terminals was two statements - handled on 2026-09-18

```apl
 terms←'x-terminal-emulator' 'konsole' 'gnome-terminal'
 'xfce4-terminal' 'xterm'
```

There is no line continuation in a tradfn, so `terms` got three names and the next line was a
standalone expression whose value went to the session. On Linux `xfce4-terminal` and `xterm` were
never searched for. The two lines are now one. Still untested: this branch needs Linux.

### 1.3 `UC.GetSpaceAndFolder`: LENGTH ERROR instead of a diagnosis - handled on 2026-09-18

```apl
 :If ({⍵⊃⍨⍸⍵.Name≡¨⊂Cmd}List ⍬)._Project
```

When `Cmd` was not in the table, `⍸` yielded `⍬`, and `⍬⊃list` returns the whole list, so
`._Project` was a 32-element vector and `:If` gave a LENGTH ERROR - at exactly the moment the two
copies of the table had drifted apart, which is what the ATTENTION comments in `List` try to
protect against.

The pick is now three statements with an `Assert` naming the command and pointing at `Admin.Make`,
and the dfn that read `Cmd` from the enclosing function is gone with it. `Test_Misc_012` covers it.

### 1.4 Smaller ones, each confirmed

Five are gone: `UC.Assert` now sets `⎕ML←1` (fixed by you on 2026-09-18);
`UC.GetTagOfLatestRelease` guards the Cider call with `9=⎕SE.⎕NC'Cider'` (2026-09-18, no
test - it needs a session without Cider); `HandleRenames` got its `0⌈` on 2026-09-18, with
`Test_API_041`; `StashListContent` documents its left argument and both result shapes, with
`Test_Stash_014` covering the vector one (the shape itself is unchanged - `]StashListContent`
promises it); and `IsDirty` ignoring untracked files is
**withdrawn**: `0<'?'+.≠⊃¨buff` counts staged as well as unstaged changes, and untracked
files cannot enter a `reset --soft` plus `commit`, so `Squash`'s guard is right as it is.

`GitHub_SSH_OK` was the last one, handled on 2026-09-18. It now collects SSH's output in a file and
signals, naming it, for anything that is not an outright "Permission denied". Measured while fixing
it: `ssh -T git@github.com` exits with **1** even on success (greeting: "You've successfully
authenticated"), and an unreachable host exits 255 with "Could not resolve hostname". Since ⎕SH
signals on a non-zero exit on Unix, the old blanket `:Trap 0` meant the function returned 0 on Linux
and macOS *whatever* happened - SSH cloning could never have worked there. Untested by the suite: it
needs a network and a key.

**Section 1 is now empty.**

## 2. Decisions that are yours, not mine

### 2.1 Files inside a new untracked folder are missed by `CompareCommits '.'` - handled on 2026-09-18

`git status --short` reports a folder that is entirely new as one entry (`?? APLSource/NewFolder/`).
That entry has no extension, so the filter for APL source files dropped it and everything inside
went uncompared.

`Status` now takes a third Boolean, `allUntracked`, which adds `-uall` to the Git call.
`CompareCommits` sets it (`0 1 1 Status folder`), and `]Status` offers it as `-allUntracked`, so
the command's own description - "reports all untracked files" - is no longer a promise it cannot
keep. It stays off by default, so the familiar output does not change. `Test_API_038` and
`Test_UC_031` cover both settings.

### 2.2 `core.quotepath` - handled on 2026-09-18

Every Git call except `U.GetPathsInCommits` relied on your global `core.quotepath=off`. On a
default Git configuration, non-ASCII paths (`Cleanup_UC∆Stash1.aplf`) come back octal-escaped and
wrapped in double quotes.

`U.RunGitCommand` now passes `-c core.quotepath=off` itself, so the whole package is settled and
`GetPathsInCommits` no longer needs its own copy. `Test_API_039` proves it: the private copy of the
fixture has `core.quotepath` switched on, and the command line still wins.

## 3. Dead or unused code

* `UC.GetChangeLog` is unfinished (`∘∘∘` on line 1) and referenced by nothing. Line 3 uses `hash2`
  before it exists, and the header localises only `y;obj`, so roughly fifteen names would become
  globals in `UC` if it ever ran - the namespace the dispatcher does `⍎Cmd` in. It carries no
  `Desc:`, so it is not dispatchable; left in place because it is your work in progress.
* `UC.AddTitles` and `UC.AddSlash` are called by nothing, and `UC.AddSlash` duplicates the live
  `U.AddSlash`.
* `U.MassageMsg` lost its last caller when `Commit` and `Squash` moved to `git commit -F`. Its
  leading comments also state that quotes cannot be escaped, which is not true: `i.Arguments`
  is parsed by the child process, where `\"` is a literal quote (checked in a real session).
* `CompareCommits_` now has three parameters nothing reads - `branch1`, `branch2` and
  `currentBranch` - because the workspace-comparison branch they served was dead and has been
  removed. Dropping them means touching `CompareCommits` as well.
* Declared but never used: `Status` (`short`, `aplNames`), `StashPush` and `StashDrop` (`msg`),
  `LogForBranch`, `Push`, `StashList`, `OpenGitShell` (`space`), `Diff` (`path`, `short`, `buff`),
  `CurrentBranch` (`project`, `rc`, `more`, `path`), `GitProjects` (`l`), `Commit` (`project`),
  `U.GetNumberOfCommits` (`flag`, `b`), `UC.StashListContent` (`n`), `UC.AddGitIgnore` (`args`,
  destructured and never read). `UC.Commit` line 35 computes `currentBranch` and never reads it.

## 4. Fixes that went in without a test, and why

`Help`'s bootstrap needs a session where `⎕SE.APLGit2` does not exist; `PrintError` needs a
half-broken installation; `LatestRelease`'s rc handling needs a failing GitHub call;
`GetOpenProjects`' `type` needs real Cider and acre projects, some without `.git` (the
`∆OPEN_PROJECTS` seam returns `type 3` directly and bypasses the computation); the three `Admin`
fixes would mean opening `Admin` up to the suite with fabricated `prjCfg`/`pkgCfg` namespaces.
`FetchFromIndex`'s switch from `--source=HEAD` to the index, and `Status`' APL name for a renamed
file, are both testable but would need `Select` automation and a linked project.

`CompareCommits_`'s cleanup is covered indirectly: `Test_API_131`, `132` and `133` drive
`CompareCommits '.'` end to end.

## 5. Not verified - both settled on 2026-09-18

`UC.Assert` and `⎕ML`: closed by setting `⎕ML←1` in the function itself, so the question no longer
matters.

`EstablishComparisonTool` versus CompareFiles' conventions: read in `aplteam-CompareFiles-5.0.0`.
911 is CompareFiles' own `Assert` number, raised for its four diagnosed conditions, and a Cancel
signals nothing at all - `EstablishCompareEXE` simply returns two empty vectors. So trapping 911
alone is correct, and a Cancel was never reported as a crash. Only the wording was wrong; the
message now reads `Cannot compare: "..."`.

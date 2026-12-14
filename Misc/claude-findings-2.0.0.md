# APLGit2 - findings not addressed<br>(review of 2026-12-09)

On 2026-12-09 six review passes covered the whole project: the main functions (in two halves), `U` and `Admin`, the user-command layer with its help files and the README, the `Test_API` test cases, and all other test cases. Seven of the bugs they found were fixed the same day and are listed in History under 2.0.0: `CurrentBranch` on a detached HEAD, Git running in the current directory when no project was open, the Cider version check, `]StashPush` with deleted and renamed files, `Squash` in a clone without a local "main", `GetMostRecentAncestor` without "main" or "master", and `AddGitIgnore` damaging an existing .gitignore. Everything else is below. Items marked "unconfirmed" were only read; all others were confirmed by following the code path, by running it in Dyalog 21.0, or with Git. Line numbers are APL line numbers, with the header as line 0; in `APLGit2_uc.dyalog` they are file lines.

Status on 2026-12-10: every heading says whether its findings were handled, decided or are still open. All were handled except finding 1.14, a few unused locals in 5.1, and section 6. Finding 1.14 was handled on 2026-12-14.

## 1. Bugs in the package

### 1.1 `Log` with `name`: blanks and deleted files - handled on 2026-12-09

`Log[56]` appends the path that `IdentifyObject` returns without quotes and without `--`. A path with a blank fails with `fatal: ambiguous argument 'Has'`, and without `--` Git takes a deleted file for a revision and fails with "ambiguous argument … unknown revision". That rules out the log of a deleted file, which is the main use of a log by name. Fix: `cmd,←' -- ',U.QuotePath …`.

### 1.2 `Log` with `branch`: detached HEAD and worktrees - handled on 2026-12-09

`Log[44]` removes only `' *'` from the output of `ListBranches`. A detached HEAD contributes `(HEADdetachedat30ef9ed)`, and a branch checked out in another worktree has the prefix `+`. Both end up after `--not`, and Git fails (`ambiguous argument '+feature'`). Fix: get the names from `git branch --format=%(refname:short)` or `git for-each-ref refs/heads`.

### 1.3 `CompareCommits '.'` and an intent-to-add file - handled on 2026-12-09

A file added with `git add -N` has the status `" A"`. `CombineStatus[12]` tests `'A'=⊃⍵` and misses it, so it is combined to `M`. `CompareCommits_` then runs `git show HEAD:path`, gets rc 128, and asserts because `M` is not one of `AD?`: "Cannot read APLSource/Bar.aplf from 118562e7; RC=128". Fix: `'A'∊⍵:'A'` on line 12, which already comes after the `'AD'` and `'D'∊` guards.

### 1.4 `Commit` hides why Git refused - handled on 2026-12-09

`Commit[40]` builds its error message from Git's stdout only. Hook rejections, gpg failures and `index.lock` errors arrive on stderr, which `RunGitCommand` returns in `msg`, so the user is told the command but not the reason. When `RunGitCommand` signals (128, "Author identity unknown"), lines 34 to 36 never run and the temporary message file stays in TEMP. Fix: include stderr in the message, and delete the file before asserting.

### 1.5 `IsGitProject` and a worktree or submodule - handled on 2026-12-09

`IsGitProject[6]` tests `F.IsDir path,'/.git'`, but in a linked worktree or a submodule `.git` is a file, so the result is 0. `GitProjects` and `Init[13]` inherit this, and `GetPathFromProject[20]` and `U.GetOpenProjects` make the same test. Fix: `⎕NEXISTS`, or ask `git rev-parse --is-inside-work-tree`.

### 1.6 `AddGitIgnore` and an acre project - handled on 2026-12-09

`AddGitIgnore` reads `(⍎space).CiderConfig` whenever `space` is not empty, but `EstablishProject` also returns acre projects, which have no `CiderConfig`. Unconfirmed: no acre project was available to run it. Fix: test `9=(⍎space).⎕NC'CiderConfig'` first. Note that the LX now requires Cider anyway (see 3.1).

### 1.7 `StashListContent` and a stash that does not exist - handled on 2026-12-09

Lines 18 to 21 run `log -1 --format=%P stash@{n}` first, which fails for a missing stash with `fatal: ambiguous argument 'stash@{0}'` and is asserted at line 20. So the branch for "No stash entries found" at lines 27 and 28 can never run, and the user gets Git's raw message instead of an empty result.

### 1.8 `StashListContent` on a subfolder - handled on 2026-12-09

Called with a subfolder such as `…/APLSource`, `EstablishProject` returns the subfolder as the path, and `StashListContent` puts it in front of Git's paths, which are relative to the root: the result was `…/APLSource\APLSource/PI.aplf`, with `APLSource` twice and mixed separators (`F.AddTrailingSep` adds `\` on Windows). `Test_Stash_012` locks this result in (see 4.1).

### 1.9 `Init` - handled on 2026-12-09

`Init[12]` sets `path`, and declining at line 15 or 24 does not clear it, so the function returns the path although its comment (line 8) promises an empty vector. For a path that is not an open project, `space` is empty and the question at line 15 starts with an empty name: " is already managed by Git; …". "Init command files with RC=" (probably "fails") appears three times (lines 17, 26, 35).

### 1.10 `CompareCommits` with an empty first hash (API only) - handled on 2026-12-09

When exactly one item of `y` is empty, `CompareCommits[31-37]` takes `1⊃,y`, which is the empty one: `path G.CompareCommits '' 'fb81580'` signals "The length of the hashes must be 4 or more characters". Three items with one empty also reach this branch, and three non-empty items give a LENGTH ERROR at line 42. The user command always passes two items, so only API users are affected. Fix: `⊃y~⊂''`.

### 1.11 `DiffBetween`'s default - handled on 2026-12-10

`DiffBetween[9-10]` defaults to `'main' 'dev'`, which fails on a `master` project or one without `dev`. The only caller (`CompareCommits[57]`) always passes two hashes, and the function is not public, so the default is never used. Fix: drop it, or use `GetMainOrMaster`.

### 1.12 `EstablishProject` compares folders case-sensitively - handled on 2026-12-09

On Windows, `'c:/users/kai/projects/usercommands/aplgit2'` gives an empty namespace while that project is open (`EstablishProject[25]`). `AddGitIgnore` then leaves out the Tatin and Dist entries without a word.

### 1.13 `]OpenGitShell` fails silently - handled on 2026-12-09

`UC/OpenGitShell[4-5]` discards `success`, so when no Git Bash or terminal is found the user gets an empty result and no message. On Linux, `OpenGitShell[24]` runs `command -v a b c d e`, which exits with 1 when none of the five exists, and `⎕SH` signals on a non-zero exit there, where the comment promises 0. The Linux part is unconfirmed: it was read, not run on Linux.

### 1.14 The `⎕SH` path (Linux and macOS without a usable .NET) - handled on 2026-12-14

All confirmed by reading only, since Windows `⎕SH` does not signal on a non-zero exit.

* `RunProcess[92-105]`: when `⎕SH` signals, `StdErr` is set from `⎕DMX.Message`, and the file that `2>` wrote is deleted unread. So Git's own text is lost, "Who are you?" in `RunGitCommand[11]` never fires, and every exit code other than 127 and 128 becomes 1. Fix: read the file into `StdErr` first.
* `U.QuotePath` and `RunGitCommand`'s `-C "path"` use double quotes, inside which `sh` still expands `$`, backticks and `\` (checked with `sh -c`). `QuotePath`'s comment promises the opposite. `⍵~'"'` also removes quotes inside a name, so `a"b` becomes `ab`. Fix: single quotes on non-Windows, and strip only an enclosing pair.
* `StashPush[21]` puts `-m "…"` on the command line, so the shell expands `$` and backticks in the message. `Commit` and `Squash` moved to `-F` for exactly this reason; `StashPush` also strips double quotes from the message (`parms.msg~'"'`).

Unconfirmed on the same path: `RunProcess[107]` may decode UTF-8 twice, if `⎕SH` already returns characters (settle with `⎕UCS⊃⎕SH'printf "\342\210\206"'` on Linux); `RunProcess[51]` matches only the Windows wording of "file not found", so on Linux with .NET a missing `git` would probably be signalled as a .NET error rather than rc 127; `RunProcess[41]` redirects stdin and never closes it, so a Git that prompts for credentials might hang.

How it was settled: the three confirmed points were fixed on 2026-12-11 (`d50413a`, `081cf95`). Of the unconfirmed ones, a missing program now gives 127 through .NET as well, checked by `Test_Misc_020`. `⎕SH` returns the raw UTF-8 bytes, so `RunProcess[112]` decodes once, as it should; this was checked with Dyalog 20.0 on Ubuntu. `RunProcess` now closes stdin right after starting the process.

### 1.15 `Restore` and a file named like a rename - handled on 2026-12-09

`Status[42]` joins the two paths of a rename into the text `old -> new`, and `Restore[10]` splits it again with `HandleRenames`. A file that was not renamed but is called `a -> b.aplf` (legal on Linux and macOS) becomes `b.aplf`. Fix: let `Status` keep the pair available rather than have callers parse it back.

### 1.16 `InitializeProject` ignores Cider's batch mode - handled on 2026-12-09

`InitializeProject[5]` has `⍝:AndIf ~parms.batch` commented out, and `parms` does not exist in a monadic function. Cider 0.55.0 passes `parms` only to a dyadic or ambivalent init function (`ExecProjectFunction_`). So opening the project with `batch←1` still asks "Set DEVELOPMENT←1 …?". Fix: `{parms}InitializeProject config` and test `parms.batch`. The function has no leading comments either.

### 1.17 `FetchHeader` - handled on 2026-12-09: removed

* `'f'FetchHeader,⊂'r←x Foo(a b)'` returns `x`: line 26 cuts at `(`, leaving `x Foo`, and the branch for a single blank (line 32) takes the first word.
* `'o'FetchHeader'Op←{' …` returns `{`: dfn operators are not handled.
* Line 3 says leading blank lines are removed, but `'f'FetchHeader'' 'r←Foo y'` returns `''`.
* The comments on lines 21 and 22 are swapped.
* Nothing except `Test_Misc_100` calls it (see 5.1).

### 1.18 Smaller ones - handled on 2026-12-10

* The Squash fallback to History (`Squash[63]`, `:ElseIf 0<|⎕NC⊂historyPath`) is taken only when `⎕NC` gives `¯1`, that is when `space` is empty and `historyPath` is `'..History'`. It then relies on `:Trap 0` around a bare `180⌶`, which breaks two conventions (no cover function, no specific error numbers). `Squash[42]` `:If 0<≢commits` is always true after the assertion before it.
* `GetPathFromProject` with a project that is not open says "Not a Git-managed folder: " with an empty path instead of saying the project is not open.
* `LatestRelease[4]` asserts "Windows only", but GitHubAPIv3 2.1.1 has no OS-specific code, and `ListIssues` has no such restriction. Both trap with `:Trap 0`.
* `ListBranches[9]` accepts the scalar `'a'` but rejects `,'a'`.
* `StashPush[8]` uses `326=⎕DR y`, which an enclosed path satisfies too; `9=⎕NC'y'` is exact.
* After `more U.Assert 0=rc`, the test `'fatal:'{⍺≢(≢⍺)↑⍵}more` can never fire (`StashList[11]`, `StashListContent[21]` and `[31]`, `Status[24]`).
* `U.FormatLog` pads an empty subject with blanks, while `ListSquashCandidates` parses the same format with `A.Split` and gets `''`. Lines 2 to 5 of `FormatLog` join "multi-line messages", but with `%s` no line ever lacks `⍙`.
* `U.NormalizeFolder` keeps the trailing separator of a two-character path: `'a/'` stays `'a/'`, against its "no trailing separator" contract. Fix: test `1<≢folder` and drop every trailing slash.
* `U.RunGitCommand[18-19]` makes up `msg` (`command,' => ',path`) when Git succeeded with nothing on stderr. No caller read so far depends on it, but it is undocumented, and the function has no leading comments at all.
* `]Squash 3.5` and `]Squash 2026-01-01` are routed past project detection, and `UC.Squash[5]` reads `_2`, which is 0, so both silently mean "let me choose".
* `]CompareVersions obj abc`: `A.ToNum'abc'` is empty, so `UC/CompareVersions[21]` `:ElseIf 10000000<⍬` probably signals instead of giving a message. Unconfirmed.
* `U.UnquotePath` does not decode Git's C escapes: `'"a\tb"'` gives `a\tb`. That matters only for control characters in file names.
* `IdentifyObject[30]` cuts the absolute path by `≢path`, where `path` comes from `git rev-parse --show-toplevel`. With a symlinked or `subst` path the two can differ. Unconfirmed.
* With a non-English Git locale, the tests for English text break: "ambiguous argument" in `GetLastCommit[6]`, "No stash entries found" in `StashListContent[27]`, "nothing to commit" in `UC.Commit`, and the English strings in `ChangeLog[13]` and `Commit[37]`. Git for Windows printed English even with `LANG=de_DE.UTF-8`, so this is unconfirmed; settle it on Linux, and consider passing `LC_ALL=C` in `RunGitCommand`.

## 2. Help, README and leading comments that contradict the code

### 2.1 Help files - handled on 2026-12-10

* `CompareVersions.apla:12-13` says YYYYMMDD means "all hashes up to and including the given date". `UC/CompareVersions[34]` keeps the commits dated on or after it.
* The `Desc:` of `UC.Diff` (and so both command tables) and `README.md:82` say the command lists changed files; it returns the patch. `Diff.apla` ("Returns a diff") is right.
* `StashList.apla:9-10`, `StashListContent.apla:7-8` and `StashPush.apla:18-19` say that answering "no" to "Act on the current directory?" throws an error. `GetSpaceAndFolder[30]` returns a message, which `Run` passes back. For `]StashListContent` without an argument and `]StashPush ?` the question is never asked.
* `StashPush.apla:24-25` says `-u` influences the default of the question "Include untracked files?", which does not exist. Without `-u` untracked files are left out of the selection. Since 2026-12-09 `]StashPush` without "?" stashes everything, and "?" refuses a staged rename; the help should say both.
* `UC/StashPush[1]` says "Stashes all files in the working area". `UC/StashPush[11-13]` (`:ElseIf ' '=1↑0⍴Args._1`) cannot be reached, because `Run` always sets `Args._2` to a nested vector. With Parse `999s`, arguments after the second are ignored.
* `Log.apla:2` says the log is shown "with ⎕ED"; it is returned.
* `Commit.apla:10` says "Since 1.3.0 quotes … are allowed"; History puts `-F` in 1.2.0.
* `ChangeLog.apla:7` says the date is "strict ISO 8601"; `--date=short` gives `YYYY-MM-DD`. Typo "Commiter's".
* `Status.apla:16-17`: `-verbose` returns a one-column matrix rather than printing, and `-view` returns `''` rather than `⍬`.
* `OpenGitShell.apla:2-3` says no argument means the current directory; it means the open project, and asks before falling back to the current directory.
* Help level 0 prints the raw Parse string as the syntax line, for example `]APLGit2.Squash 2s -m=`.
* `]Version -???` prints the paragraph about project options, which does not apply to `Version` (`Help[41-42]`).

### 2.2 README - handled on 2026-12-10

* Lines 43, 48 and 54, and `UC/help/ProjectOptions1.apla:2-4`, say Cider is not required and acre works the same way. The LX now refuses to load without Cider (see 3.1).
* Line 30 says all functions are available in the API, while line 96 lists `]Restore`, which is not.
* Line 32 says `]Commit` offers `git add .`; the code runs `add -A`.
* Line 106 says `]Status` reports the current branch; it does only with `-verbose`.

### 2.3 History, 2.0.0 - handled on 2026-12-10

* The Cider requirement is stated twice (the line "APLGit2 now needs at least Cider 0.55.0, therefore LX checks for it. ", which also has a trailing blank, and the end of the #21 entry), and is not listed under "Breaking changes", although an acre-only user can no longer use APLGit2.
* The two `]Restore` entries lack the "Bug fix:" label, and the second does not say what happens now.

### 2.4 Leading comments - handled on 2026-12-10

* `Status`: line 9 says "a matrix with 3 columns" and lists four; lines 10 and 11 say "one of ADM", but Git also reports `R`, `C`, `U`, `?`, `T` and blank; line 14 spells `noAPLnames`, the variable is `noAplNames`; "th WS".
* `CompareCommits`: line 2 says an empty `⍵` compares with "the checkout commit"; it compares HEAD with HEAD~1 on main or master, and with the merge-base elsewhere. Line 7 says it returns two items; it returns four. Typo "ingored".
* `CompareCommits_`: line 2 says "Suppress copies and renames", but renames are compared (as `M`); what it suppresses is C, T and U.
* `Log` documents only `since` and `verbose`; `branch`, `max`, `name` and `commit` are missing. `commit` returns the commits newer than the given one (`Log[62-68]`), and nothing says so. Typo `'YYY-MM-DD'` (line 11).
* `Squash` uses a single `\` at the end of its comment lines where every other function uses `\\`, so the row `Methods` shows for it ends in a stray `\`. Line 17 says it returns 0 "in case the user quit", but declining the main/master question signals "Cancelled by user".
* `ChangeLog[5]` says "strict ISO 8601".
* `Commit[5]` says `y` "must come with a second" Boolean (and the sentence is unfinished); the second item is optional. It does not say that a message given with amend replaces the old one.
* `AddGitAttributes[4]` promises a message but returns `⍬` when the user declines the first question.
* `AddGitIgnore` reports "created" after the user chose Replace, and its header never says what `y` is or what is returned.
* `EstablishProject[6]`: "effect" for "affect". `ADOC_Doc`: "# APGit2", "an exceptions".
* `U.QuotePath`: see 1.14. `U.GetOpenProjects[4-5]` describes what `SelectProject` needs rather than what it does itself.
* `Admin.InjectListOfObjectsIntoUserCommandScript` has no leading comments, and `Make` does not document `flag`.
* Typos: "uncommited" (`IsDirty`, `Status`), "qualfied" (`ListBranches`, `StashList`, `Status`), "udated_at" and "senstitive" (`ListIssues`), "create" for "created" (`StashPush[4]`), "seperator" (`GetLogFormat[4]`), "ridden us of" (`FormatLog[6]`), "UseShellEexecute" (`RunProcess[3]`).

## 3. Decisions that are yours

### 3.1 Cider as a requirement - decided on 2026-12-09: neither Cider nor acre is required

`InitializeGitUserCommand` asserts `9=⎕SE.⎕NC'Cider'`, so in a session without Cider every `]APLGit2.*` command signals "Cider is required but not available". Either soften the check, or update the README, `ProjectOptions1.apla` and History (as a breaking change). `UC.GetSpaceAndFolder[30]` `(9=⎕SE.⎕NC'Cider')/…` is now always true.

### 3.2 Functions without a caller - decided on 2026-12-09: removed

`LatestRelease`, `ListIssues` and `LogForBranch` are called only by tests (`ListIssues` not even by one: it is in neither `Public` nor `UC`). `GetTagOfLatestRelease` was their last caller. Removing `LatestRelease` and `ListIssues` would remove GitHubAPIv3, and with it HttpCommand and OS, from the dependencies. `Branch` (a synonym of `ListBranches`), `DiffBranches` and `FetchHeader` are in neither `Public` nor `UC` and are called only by `Test_API_001`, `Test_API_020` and `Test_Misc_100`. Publish or remove.

### 3.3 Which code the user-command tests run - decided on 2026-12-09

In batch, `Initial[30]` erases `DEVELOPMENT`, and interactively the default answer (Enter) picks `⎕SE`. Either way every `Test_UC` runs the installed package, and only two `⎕←` lines in the session say so. So a fix in the source passes the `Test_UC` tests only after Make and a reinstall; that is what happened with `Test_UC_120` on 2026-12-09. Options: print `⎕SE.UCMD'APLGit2.Version'`, assert in batch that `⎕SE.APLGit2.Version≡G.Version`, or default to `DEVELOPMENT←1`. `Initial[38]` also keeps its own copy of the rule in `UC.GetRefToAPLGit2` (without the `9=#.⎕NC'APLGit2.APLGit2'` part), and the question at line 32 ("Run code in ⎕SE when a user command (rather than #.APLGit2) ?") is hard to parse.

The fixes made to `APLGit2_uc.dyalog` on 2026-12-09 (`]StashPush`) take effect only after Make and a reinstall for the same reason: the uc script is always the installed one.

### 3.4 `CreateStashPushParms` is not in the API - handled on 2026-12-09

`StashPush`'s documentation sends API users to it, but it is in neither `Public` nor `API`, so an API user has to build the namespace by hand with all four variables, or line 18 gives a VALUE ERROR.

## 4. Tests

### 4.1 Tests that cannot fail, or check the wrong thing - handled on 2026-12-10

* `Test_UC_200` loops over `Public` (API functions) rather than the user commands. Six names are not commands, and they pass because SALT's answer "No commands or groups match ]aplgit2.currentbranch …" contains the searched string. `]Restore -?` is never tried. Fix: iterate over `G.UC.List ⍬` and check for text only real help contains.
* `Test_ZZZ_998[20]` uses `report←` where `[12]` used `report,←`, so the CHECK hits are thrown away, and the report is printed only inside the TODO branch.
* `Test_API_172` sets neither `R←T._Failed` nor `⎕TRAP`, so a failing `PassesIf` leaves `R` undefined. Its input `'1999-10-20 09:08:07'` is already the output format, so an identity function passes; GitHub's `…T…Z` is never tested.
* `Test_API_160` checks only that `Commit` returned two non-empty lines, which "nothing to commit" also does.
* `Test_Misc_001` checks only in the `:Else` branch of its traps, so it passes if `U.Assert` signals nothing.
* `Test_UC_015[29]` compares the number of squashed commits with the number the fixture had before; both happen to be 3.
* `Test_Misc_009` repeats the implementation of `U.IsNetCore` (`1 1≡2↑2250⌶0`) and cannot fail; it also calls the I-beam inline.
* `Test_Stash_012` expects the wrong path of 1.8, and its comment on line 16 gives a wrong reason for the empty APL names (the files are no longer on disk).
* `Test_API_037[22]` demands only fewer rows where exactly 1 is right; `Test_API_101` and `102` check only `0<≢`.
* `Test_UC_006[24]` never checks `result3`.
* `Test_UC_110[18]` returns `_NoBatchTest` when the user declines; Tester2 5.0.0 has `_SkippedByUser`.

### 4.2 Tests that leave state behind - handled on 2026-12-10

* `Test_API_021[50]` uses `RmDir` on a repository with commits, which cannot delete `.git`'s read-only files (`1 19 FILE ACCESS ERROR`), and discards the result. Every run leaves a folder `APLGit2-Test_API_021_*` in TEMP; three were there on 2026-12-09. `Test_UC_110[43]` does the same (unconfirmed whether it fails). Fix: `RmDirByForce` with an assertion.
* `Test_API_020[17]`, `Test_UC_004[20-21]` and `Test_UC_110[34]` use `→T.PassesIf`, which returns 0 on failure and so skips `∆TidyUp`. `Test_API_020` then leaves `#.CommTools` open; `Test_UC_004` leaves automation in CommTools, and the next `AddAutomation` for the same ID asks "overwrite?", which stops a batch run. Fix: `→T.GoToTidyUp`.
* `Test_Stash_003`, `Test_UC∆Stash1_003` and `Test_UC∆Stash2_003` do not clear the stash in their tidy-up, so a failure between push and pop also fails `Test_Stash_011` and `Test_UC∆Stash1_011`.
* `Test_Stash_012` and `_013` work in the shared `#.Proj_1` although `Initial_Stash` creates `∆StashDir` for that purpose; each `StashPush` sweeps up everything pending in `∆Folder1`. `_013` re-fixes `#.Proj_1.WhoAmI` with an extra comment, then stashes the file and clears the stash; with `watch:"ns"` the workspace keeps the comment while the file reverts.
* `Test_UC∆Stash2_001` never writes `file_1.txt`, so its first stash takes the untracked `cider.config` that `CreateProject` left behind, and the `clear` deletes it for good. `Test_UC∆Stash2_003[17]` depends on that.
* `Test_UC∆Stash1_030[38]` deletes `'file_2.txt '` with a trailing blank.
* `Cleanup_Stash[4]` and `Cleanup_UC∆Stash1[4]` expunge `∆StashDir` only inside the `IsDir` branch.
* `Test_API_141[13]` uses `Assert` rather than `GoToTidyUp`, so a failure leaves automation behind; its comment "the user did not enter 2" is stale.
* `Test_API_005[8]` calls `∆ModifyCounter ∆Folder1` for no stated reason and leaves an untracked `Counter.aplf`, which `Test_API_160` then commits.
* Unconfirmed: two `APLGit2-CompareVersions_*` folders were left in TEMP on 2026-12-09; their origin is not known.

### 4.3 Tests that depend on the order they run in - handled on 2026-12-10

* `Test_API_002` expects `Status ∆Folder1` to be exactly one row; it passes only because Tester2 sorts by name.
* `Test_UC_014[13]` expects exactly 5 commits in `∆Folder1`: 2 from `Initial`, 2 from `Test_API_160`, 1 from `Test_UC_004`.
* `Test_Stash_012` and `_013` need `Test_API_160` to have committed the staged change `Initial[61-62]` leaves in `Proj_1`.
* `Test_UC_006` expects a diff in `Proj_3` after `Test_UC_004[37]` has committed there.
* Unconfirmed: `Test_UC_002` and `Test_UC_020` to `022` pick project 1 of whatever `GetOpenProjects` lists; a user project without `main` listed first would fail `Test_UC_022`.

### 4.4 Not covered - handled on 2026-12-10

* No `Test_UC` for `]AddGitIgnore`, `]Restore` or `]Version` (the command `CLAUDE.md` describes as once silently broken). `]CompareCommits` and `]OpenGitShell` are covered only by tests that skip themselves in batch, `]StashListContent -noAPLnames` only on directories.
* `IsDirty` returning 1 is never checked, so an `IsDirty` that always returned 0 would pass the whole suite, and `Squash`'s guard depends on it.
* `GetLastCommit` with a branch, and its "Branch is unknown" path; `Init` without quiet.
* Only 3 of the 28 API covers are ever called through `G.API`, and `Test_API_180` checks only their nameclass.
* `Test_AAA_001` compares `UC.List` with its injected copy but not with the `Desc:`, `Parse:` and `Project:` comments, so a changed `Parse:` line without Make passes; it skips the injected `MinimumVersionOfDyalog` line too. Fix: compare `##.Admin.GetCommandTable` with `↑(G.UC.List ⍬).(Name Parse _Project Desc)`.
* `Test_API_142` (manual, ⎕ED) could run in batch with the `AskForText 'NoOfSquashsComment@'` automation `Test_UC_121` uses.
* `Test_API_148` needs a network and has no guard, so offline it errors rather than returning `_NotApplicable`.

### 4.5 Comments in tests - handled on 2026-12-10

About 30 first comment lines break the rule (one complete sentence, no Markdown):

* Cut off mid-sentence: `Test_API_024`, `025`, `026`, `028`, `030`, `031`, `032`, `033`, `035`, `036`, `039`, `040`, `132`, `133`; `153` runs into line 2; `Test_AAA_001`, `Test_UC_031`, `Test_Misc_012`.
* Markdown: `Test_API_028` and `Test_AAA_001` (backticks); `Test_API_021` ends in `\\`.
* "Runs "X"" without a full stop and without saying what is checked: `Test_API_001` to `014`, `016` to `018`, `022`, `023`, `100` to `102`, `140` to `144`, `151`, `160` to `162`, `170`, `171`, `174`, and many `Test_UC` tests.
* Wrong: `Test_API_020` says "Runs Diff" but tests `DiffBranches`; `Test_API_173` says "Runs BeautifyDateTime" but tests `IsGitInstalled`; `Test_API_148` says "ListIssues on "main" with negative confirmation"; `Test_UC_009` repeats `Test_UC_008`'s line; `Test_UC_020` to `022` name "]GetLastCommitHash"; `Test_UC_101` says "Runs all user commands" (it runs 10 of 23); `Test_API_100` refers to a "Test_ZZZ_900" that never existed.
* Imperative, and "AddGitignore": `Test_API_152`, `153`. Typos: "squased" (`141`, `142`), "positiv" and "APL2Git" (`143`), "everwhere" (`100`).
* Other comments: `Test_API_161[13]` "Without confirmation an error must be thrown" (copied from `162`), `[16]` "One less than before" where it checks one more, and no `⍝Done`. `Initial[1-5]` says "two namespaces" and "two Cider projects"; it builds three and opens a fourth. `Prepare[1]` ends mid-sentence, and "is creates" (line 4). `∆UCMD` has no leading comment.

### 4.6 Style in tests - handled on 2026-12-10

* `Test_UC_005[10]` assigns `buff` without localising it, so it lands in `TestCases`.
* In `Test_API_001`, `029`, `035`, `144`, `160` and `162`, `→T.FailsIf 1` or `→T.GoToTidyUp 1` sits inside `:Trap 0`, so with `stopFlag` set the 999 is caught and the stop happens a line later.
* The three guards "fixture must be clean" (`Test_API_015[9]`, `042[12]`, `133[16]`) are bare `→0`, which records no line number.
* `##.APLGit2` and `G` are mixed for the same namespace (`Test_API_016` to `018`, `141`, `142`, `148`); `Test_API_140` uses "First test commit" three times.
* Unused locals: `was` (`Initial`, `Test_UC_120`, `121`), `dir2` (`Initial_Stash`, `Initial_UC∆Stash1`), `msg2` (`∆Initialize`), `ask answer options` (`Prepare`), `ref` (`Test_UC_001`), `rc msg` (`Cleanup`, `Test_Stash_012`, `013`), `msg` (the `UC∆Stash2` tests).
* `Cleanup` erases `A` and `F` but not `G` or `APLGit2`. `Test_Misc_100` has two pairs of identical lines (15/16, 36/37). `Test_Stash_011[13]` and `[17]` and `Initial_UC∆Stash2[13]` leave a result on display. `Test_Misc_004[5]` is not indented.
* `∆Initialize[9]` matches the old wording "warning: LF will be replaced by CRLF"; current Git says "warning: in the working copy of '…', LF will be replaced…". The branch runs only when rc≠0, so it is effectively dead.

## 5. Dead code and duplication

### 5.1 Dead or unused - handled on 2026-12-10, except for some unused locals

* From the 2026-09 review, still true: `UC.AddTitles` and `UC.AddSlash` (no caller; `UC.AddSlash` duplicates `U.AddSlash`); `U.MassageMsg` (no caller, and its comment about quotes is wrong); the three unused parameters of `CompareCommits_` (`branch1`, `branch2`, `currentBranch`); unused locals in `Status` (`short`, `aplNames`), `StashPush` (`msg`, and `folder` too), `LogForBranch`, `StashList`, `OpenGitShell` (`space`), `Diff` (`path`, `short`, `buff`), `CurrentBranch` (gone with its rewrite on 2026-12-09), `GitProjects` (`l`), `Commit` (`project`, and `space`), `U.GetNumberOfCommits` (`flag`, `b`), `UC.StashListContent` (`n`), `UC.AddGitIgnore` (`args`); `UC.Commit[35]` computes `currentBranch` and never reads it. `UC.GetChangeLog` is gone.
* New: `ChangeLog` declares `project`, `space`, `allProjects` and `bool` and uses none; `IsGitProject` localises `list`; `GetMostRecentAncestor`'s `space` is never read; `IdentifyObject[29]` assigns `space`, which nothing reads; `GetLogFormat` localises `TAB`.
* `U.GetGitAttributes` is called only by tests and `∆Initialize`; `AddGitAttributes` writes a different list inline, so the tests check, and the fixture uses, content no user gets. `U.GetValidFileExtensions` is called only by `Test_Misc_008`, duplicates `ListOfDyalogFilesExtensions`, contains `'array'` and lacks `apla`. `U.IsNetCore` is called only by `Test_Misc_009`.
* `CompareCommits_[42-46]`: `CompareCommits[65]` already filters the list to `ListOfDyalogFilesExtensions`, so the `:Else` branch cannot run, and `header` (line 44) is never read. Line 5 lower-cases the extension, but `CompareCommits[65]` compares case-sensitively, so a `.APLF` file is dropped before it gets there. `header1` and `header2` (lines 38, 39) are the same expression.
* `U.RunGitCommand[15-16]` tests for cmd.exe's "'git' is not recognized", which cannot happen: on Windows `RunProcess` never uses `⎕SH`, and on .NET a missing executable is already rc 127.
* `U.AcreIsAvailable[11]` traps with `:Trap 0`; `⎕SE.UCMD` on an unknown command signals 911, so `:Trap 911` is enough.

Still open on 2026-12-10: `Status` declares `short` and `aplNames`, `Commit` declares `project`, and `U.GetNumberOfCommits` declares `flag` and `b`. None of them is used.

### 5.2 Duplicated facts - handled on 2026-12-10

* `'main' 'master'` is written out in `GetMainOrMaster`, `GetMostRecentAncestor`, `ListSquashCandidates`, `Squash`, `Status[30]` and `CompareCommits[21]`.
* The `⍙` separator: `GetLogFormat`, `FormatLog`, `GetCommitCaption`, `ListSquashCandidates`, `U.GetPathsInCommits[10]` and `Log[65]`. One parser for `GetLogFormat`'s output would remove most of them (see 1.18 for how the two current parsers differ).
* Five `Assert` functions: `Assert` (EN 11), `U.Assert` and `UC.Assert` (EN 811), `Admin.Assert`, and `A.Assert`, which already takes `cond EN`. They behave differently too: `U.Assert 1 1` signals, `A.Assert 1 1` passes. The `⊃∊⍵` in `1↓(⊃∊⍵),11` is dead. Functions that trap 811 mix both, so `Diff[12-13]` signal 11 while `Diff[25]` signals 811, and `Test_API_013` depends on that split.
  * Decided on 2026-12-10: everything APLGit2 refuses signals 811. The top-level `Assert` is gone and its callers use `U.Assert`.
* 811 is defined in `U.ErrNo` and `UC.ErrNo`, and written as a literal in 11 more files.
* "It appears that Git is not installed" is written four times (`RunGitCommand` twice, `RunProcess` twice); `RunProcess` is general, yet it reports a Git-specific message.
* `U.AddSlash` is `'/'F.AddTrailingSep`, and `GetSourceFolder[12]` has another inline copy.
* The version parser `{⊃⊃(//)⎕VFI ⍵/⍨2>+\⍵='.'}` is in `RunProcess[24]` and `UC.AtLeastVersion`, and is `A.AtLeastVersion`; only the copy in the uc script has to stand alone.
* `cider.config`'s `USER.MinimumAplVersion` duplicates `apl-package.json`'s `minimumAplVersion`, and nothing reads it. `Admin.UpdateCommandTable[7]` hard-codes `APLSource/APLGit2/UC`, which `apl-package.json`'s `source` already says.
* The commands that take `-project=` are listed by hand in `UC.Help[21,25]`; they could be derived from the Parse strings in `List`. `'Version'` is special-cased in `Run[142]`, `GetSpaceAndFolder[8]` and `Help[10]`, where the table could supply it.
* The Status column legend is in both `Status.apla:4-9` and `UC.Help[34]`. `'all'` as Diff's default is in both `UC/Diff[6]` and `Diff[11]`.
* `GetPathFromProject[3-18]` rebuilds the list of Cider and acre projects that `U.GetOpenProjects` already builds; `OpenGitShell[4-9]` special-cases `'.'`, which `EstablishProject` already handles.
* `Initial_Stash` and `Initial_UC∆Stash1` are identical, and so are `Cleanup_Stash` and `Cleanup_UC∆Stash1`; `Initial_UC∆Stash2[7-11]` repeats the same five lines. The `'stash@'` parser is copied into six tests. `Test_UC_030[14,31]` set `∆OPEN_PROJECTS` by hand instead of calling `∆SetOpenProjects`. Checks for `IsGitInstalled` (`Test_API_010`, `151`, `173`), `Methods` (`017`, `023`, `174`) and `Version` (`022`, `171`, with different expectations) are repeated.

### 5.3 Style - handled on 2026-12-10

* `AddGitIgnore` uses both `F.` and `FilesAndDirs.` for the same package; `U` uses both `F.` and `##.F.`.
* `RunProcess` names the `⎕DMX` copy `dmx`, and line 58 (`dmx.Message ⎕SIGNAL dmx.EN`) loses `EM` while `Message` is often empty. Two paths set `StdOut` to `''` rather than a vector of lines. Lines 5 and 6 use `⍵[0]`/`⍵[1]` notation.
* `F.Dir`, deprecated in FilesAndDirs 7.1.1, is still used in `FindFileInSourceFolder[9]` and `Admin.GetCommandTable[14]`.
* `Log[65]` has two diamonds in one dfn line.
* `CompareCommits[46]` truncates hashes to 8 characters, which could become ambiguous in a very large repository. Unconfirmed.
  * Decided on 2026-12-10: left as it is.

## 6. Outside the project - open

`~/.claude/apl.md` says (lines 26-28 and 63) that a dfn falling off the end on an assignment returns nothing, so `x←Foo 5` with `Foo←{y←⍵+1}` is a VALUE ERROR. In 18.2 and 21.0, `x←Foo 5` gives 6, and so does a guarded dfn whose taken path ends on an assignment; `Foo 5` alone displays nothing. So the dfn returns the assigned value as a shy result, and that section needs correcting.


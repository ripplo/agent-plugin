---
name: review
description: "Start, wait for, and address a Ripplo code review. Use when the user pastes a Ripplo code review id or a pull request URL, asks to run or rerun a Ripplo review, says 'address the review', or asks what Ripplo found. Starts reviews with the CLI, checks their status until they finish, pulls the published issues, renders the failing frames, classifies each issue, fixes the app in the working tree."
---

# Address a Ripplo code review

Input: a code review id, optionally followed by `issue <number>`, or a pull request URL to review. Output: the app fixed in the working tree, one short report per issue. When an issue number is named, address that issue only.

A third input is an issue Ripplo sent to a cloud agent. That text lists the issue's fields and evidence and says to add `--routine` to every `npx ripplo@latest` command. For it, start the loop below at step 2 with the fields given. `issues show <number>` gives the issue's full history. When the change was intended, say so in the pull request description. Open the pull request the text asks for, then review it with Start and wait and the loop, as the text says.

## Ripplo issues are not GitHub issues

A Ripplo issue is a finding that a Ripplo review published. It lives in Ripplo, and its number counts up within the Ripplo project. `issue 3` means Ripplo issue 3 of the project, read with `npx ripplo@latest review <codeReviewId>` or `npx ripplo@latest issues show 3`.

A GitHub issue lives in the repository's issue tracker and has its own numbers. A Ripplo issue number never matches a GitHub issue or pull request number. Never look up a Ripplo issue with `gh issue` or the GitHub API, and never file one on GitHub.

When you name a Ripplo issue to the user, write it as a Markdown link to its `url` from the CLI, such as `[Ripplo issue 3](<url>)`. Never write a bare `#3`, because many terminals and GitHub link it to GitHub issue 3.

Everything comes from the CLI. Never query Ripplo any other way. When the input ends with a `Server: <url>` line, it is not part of the id or issue: prefix every `npx ripplo@latest` command with `RIPPLO_SERVER_URL=<url>`.

```sh
npx ripplo@latest review start <prUrl> [--depth fast|deep] [--app-url <url>] [--auth <name>] [--note <text>]   # review the latest commit, prints codeReviewId (JSON)
npx ripplo@latest review status <codeReviewId>     # stage, reviewed commit, and latest commit (JSON)
npx ripplo@latest review <codeReviewId>            # open issues of the review and uncoverable workflows of the published attempt (JSON)
npx ripplo@latest explain <runId>                  # failures per starting state and step, with nearby evidence (JSON)
npx ripplo@latest snapshot <runId> --offset <ms>   # PNG + rrweb-tagged HTML of that frame
```

`explain` and `snapshot` save the run's `behavior.jsonl` to `$XDG_CACHE_HOME/ripplo/runs/<runId>/` on first use, defaulting to `~/.cache`, so you can search it. `snapshot` also saves `recording.jsonl` there. It holds the page events that `snapshot` replays. Sign in first if any command says so: `npx ripplo@latest login`.

## Start and wait

- A pull request URL: run `start`, then wait for the `codeReviewId` it prints. `"alreadyRunning": true` means a review of the pull request was already in progress and nothing new started, so wait for that one. `"waitingForPreview": true` means the pull request has no preview in a deploy comment yet. The review starts once one is posted and `status` reports `previewBuilding` until then. When it says the pull request has several preview URLs, ask the user which one and pass it with `--app-url`. A pull request that was reviewed before is reviewed again with the last run's depth, app, and auth connection, unless a flag says otherwise. Pass `--note <text>` when the user has something for the reviewer to know about the pull request. The note is not saved when `"alreadyRunning"` is `true`.
- A code review id: run `npx ripplo@latest review status <codeReviewId>`. When `stage` is `published`, continue with the loop below. Otherwise wait for it.

`status` prints `stage`, `reviewedSha` (the commit the published review ran on), `latestSha` (the pull request's latest commit), and `failure`. While the review is in progress `stage` is `previewBuilding`, `previewFailed`, `queued`, or `running`. It ends as `published`, `failed` (with `failure` saying why), or `stopped` (canceled, or nothing running and nothing published).

A review takes up to 30 minutes, 45 with `--depth deep`, plus any wait for the preview to deploy. Wait with this loop. Run it as a background command when your agent has one (the Monitor tool in Claude Code), otherwise as a shell command, at the longest timeout allowed. Then keep working or end your turn:

```sh
until out=$(npx ripplo@latest review status <codeReviewId>) || exit 1; grep -qE '"stage": "(published|failed|stopped)"' <<<"$out"; do sleep 30; done
```

The command stops at its timeout, which is shorter than most reviews. When it expires before the loop ends, run the same loop again. When the user asks how the review is going, run `status` once and tell them the stage in one line. Ripplo itself waits for the preview, so never check the preview yourself. The loop exits with an error when `status` fails. Run `status` once to see the message and tell the user. When the loop ends, run `status` once more. `published` with `reviewedSha` equal to the commit you expect: run `npx ripplo@latest review <codeReviewId>` and continue with the loop below. `published` with an older `reviewedSha`: the review you waited for ran on an earlier commit, so run `start` again and wait for the new review. `failed` or `stopped`: tell the user.

## Loop, per issue

1. **Read the issue.** `title`, `body`, `number` (the Ripplo issue number), `url`, `kind` (`regression`, `new`, or `existing`, relative to the reviewed change), `appearance` (`behavior` or `visual`), `workflow` (the workflow slug, or `null` when no workflow test found the issue), and `evidence` (`runId`, `frameMs`). The body is the reviewer's claim. Verify it, do not trust it.
2. **See what the reviewer saw.** `npx ripplo@latest snapshot <runId> --offset <frameMs>`, then open the PNG. The rendered frame is the evidence. A string in `behavior.jsonl` can be the test's own assertion text.
3. **See what failed.** `npx ripplo@latest explain <runId>`. Each failure carries its `place` (the starting state or the step), its `detail` (a model failure such as a state mismatch or a missing outcome, a failed element check, or a driver error), the network, console, and span events in the 4s before, and `snapshotOffsetMs` for the frame. A state mismatch lists the expected and observed state. Grep the cached `behavior.jsonl` by `"kind"` only for detail explain did not surface.
4. **Decide.** Either the app is wrong, or the claim is. Fix the app when the frame shows the broken behavior. When the frame contradicts the claim, say so with the run id and frame, and change nothing. Never change app behavior just to make a finding disappear. When the change was intended and the workflow expects the old behavior, say what the app now does in the pull request description. The next round reads it and updates the workflow instead of reporting the issue again.
5. **Prove the frame, not the diff.** Before saying fixed, reason from the rendered frame and the failing check to the code you changed. Never conclude from a log string or a toast.

Issues are independent. Fan out to subagents when there are many, one issue or one shared file cluster per agent, each told to load the `ripplo:review` skill first.

## Finish

Report per issue: fixed, disputed, or intended with the comment id, what changed, run id and frame you checked. When `uncoverable` is not empty, say how many workflows the review could not cover. When some have `appChangeCanCover` true, say that the `ripplo:cover` skill, run with `<codeReviewId>`, adds what those need. Say that Ripplo cannot cover the rest yet and that the user can contact Ripplo at mail@ripplo.ai about them. Do not act on them here. Tell the user to push. A review of the new commit is the proof. Once the push is on the pull request, offer to run `npx ripplo@latest review start <prUrl>` and wait for it as described above.

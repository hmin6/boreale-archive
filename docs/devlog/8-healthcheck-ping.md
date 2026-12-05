# #8 Add a dead-man's switch for missed runs
Date: 2026-12-05
PR: #13

## What I did
Added a healthchecks.io dead-man's switch to the snapshot workflow. Every run now pings a
check: a success ping when all sources were fetched and the commit was pushed, `/fail`
otherwise. If no success ping arrives within 12 h + 6 h grace, I get an email.

## Why
Between Dec 1 and Dec 3, two gaps between runs exceeded 24 h and 11 h 12 min of solar wind
was lost, while every run that did start reported "6/6 ok". A run that never starts can't
fail, so nothing alerted. A dead-man's switch alerts on the ping that doesn't arrive.

## How it works
- `.github/workflows/snapshot.yml` has a new "Ping healthchecks.io" step between the commit
  step and the final "fail the run" step.
  - `if: always()`, so failed and cancelled runs still report `/fail`.
  - It sends a success ping only when `steps.fetch.outcome` and `steps.commit.outcome` are
    both `success`. The commit step only succeeds after `git push` worked. A step with
    `continue-on-error` keeps its real `outcome` (`failure`); only its `conclusion` turns
    green.
  - `continue-on-error: true` plus `curl -fsS -m 10 --retry 5` (the flags healthchecks.io
    recommends) and a 3-minute step timeout, so a healthchecks.io outage never fails an
    archive run.
  - A POST body (`fetch=… commit=… sources=6/6 ok`) shows up in the check's event log.
- The ping URL is the repo secret `HEALTHCHECK_URL`. I stored it with `gh secret set`, so it
  never appeared in a chat or a file. The workflow reads it through `env:`, and GitHub
  masks it in logs.
- A `workflow_dispatch` input `test_fail_ping` makes a manual run ping `/fail`, so the alert
  can be tested in minutes instead of waiting 18 h.
- README has a new "Monitoring" section.

## Problems I hit
- Testing the dead-man's switch the way the issue described (pausing past period + grace)
  would take 18 hours. Instead: a manual `/fail` run, then temporarily shortening the
  check's period and grace after a real ping.
- The healthchecks.io docs don't say what the minimum period and grace are, whether editing
  the period re-evaluates the check, or whether a recovery email is sent. The manual tests
  answered these: the dashboard minimum is 1 minute for both, and a recovery ("UP") email
  is sent when a down check gets a success ping.
- **Finding: shortening the schedule only tests the alert if the last ping is still
  fresh.** In my first attempt at the missed-ping test I set 1 min / 1 min at 02:12,
  when the last ping (02:05) was already overdue. The check flipped up → down at 02:13,
  but no alert was sent; the event log showed only the earlier failure email. On the
  retest I set 1 min / 1 min right after ping #4 at 02:23, while it was still within the new
  schedule. At 02:25 the check went down on its own and the DOWN email arrived ("success
  signal did not arrive on time, grace time passed"). So a status change caused by editing
  the schedule doesn't alert. Only a ping that really goes missing does.
- The check still had default settings when the first ping arrived. I renamed it and set
  12 h / 6 h during test 1.
- An automatic permission check in my editor blocked the edit that added the
  `test_fail_ping` input, so I approved it by hand.
- To check that a failed ping doesn't fail the run, I set `HEALTHCHECK_URL` to a placeholder
  (`https://hc-ping.com/00000000-0000-0000-0000-000000000000`) and ran the workflow.
  [Run 47494911530](https://github.com/hmin6/boreale-archive/actions/runs/47494911530)
  logged `curl: (22) The requested URL returned error: 400`, but the run still concluded
  success and pushed its snapshot (`29efa7c`). It returned 400, not the 404 I expected, and
  curl didn't retry because a 400 isn't a transient error. After I restored the real secret,
  [run 47495018455](https://github.com/hmin6/boreale-archive/actions/runs/47495018455)
  logged "Pinging success" with no curl error.

## What I learned
The dead-man's-switch idea was the new part. I was used to checking for errors, but this
checks that a success arrived, so it catches the failure where nothing runs at all. Also:
`steps.<id>.outcome` is the result before `continue-on-error`, `conclusion` is after, which
is why the ping step reads `outcome`.

The missed-ping test surprised me. Shortening the schedule after the check was already
overdue flipped it to down without an alert, so attempt 1 tested the edit, not a missed
run. Next time I'll let the system reach the failure on its own, the way it would in
production, and check the alert log instead of only the status.

The hardest part was not being able to wait 18 hours for a real missed run. Shrinking the
schedule was the workaround, and it's what caused the misleading first attempt. Keeping the
ping URL out of chat was easy once it lived only in the repo secret.

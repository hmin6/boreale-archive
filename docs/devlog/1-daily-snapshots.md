# #1 Archive daily snapshots of short-retention data
Date: 2026-11-05
PR: #3

## What I did
Built a small archive that saves NOAA SWPC forecasts and real-time data exactly as
published, twice a day. It has one standard-library Python script, a scheduled GitHub
Actions workflow that commits the results, and a manifest with a SHA-256 for every file.

## Why
NOAA keeps these products for 24 hours to 75 days. The as-issued versions are Boreale's
benchmark and the only record of what a live model actually sees, so they have to be
saved before they disappear.

## How it works
- `snapshot.py` fetches each source on its own (30 s timeout, 3 tries for connection
  errors and 5xx). It writes the raw bytes to `snapshots/<source>/<YYYY>/<MM>/<time>Z.<ext>`
  and appends a `manifest.csv` row whether the fetch worked or not. Files are opened in
  `"x"` mode, so an existing snapshot can never be overwritten.
- The solar wind JSON (about 2.5 MB and 1.4 MB) is gzipped with `mtime=0`, so the same
  input always gives the same bytes. The manifest hash is of the raw bytes before gzip.
- `.gitattributes` marks `snapshots/** -text`. With `core.autocrlf=true` on my Windows
  machine, git would otherwise turn LF into CRLF in the text snapshots at checkout, and
  their hashes would no longer match.
- `snapshot.yml` runs at 05:17 and 17:17 UTC with a concurrency group and
  `contents: write`. The fetch step has `continue-on-error`, so the commit step always
  runs and a final step marks the run failed if any source failed.
- Every action is pinned to a full commit SHA, because this job can push to main.
- Tests use fake fetchers and a fixture that blocks sockets, so they never touch the
  network.

## Problems I hit
- **The issue's assumptions were out of date.** The 7-day solar wind files are gone. The
  live ones, under `json/rtsw/`, hold only 24 hours, from SOLAR-1, ACE and IMAP. That is
  why the schedule moved to twice daily: a late once-a-day run would leave gaps.
- **The forecast discussion is issued twice a day** (00:30 and 12:30 UTC), so a single
  daily run would only ever catch one of them.
- **GFZ's space weather server was unreachable** from two networks, so its Kp forecast URL
  couldn't be confirmed. It moved to #2 instead of using a URL from memory.
- **The NOAA website moved** from `www.swpc.noaa.gov` to `www.spaceweather.gov`. On Windows,
  curl couldn't complete the TLS handshake with the new site, so I used Python for those pages.
- **`gh issue view 1 --comments` printed nothing**, though it exited 0. The `--json` form worked.
- **actionlint failed to install** (binary download failed), so the workflows were checked
  by parsing the YAML instead.

## After merge
In the first month, two gaps between runs were longer than 24 hours: 30 h 43 min
(Dec 1 07:43 to Dec 2 14:26 UTC) and 28 h 22 min (Dec 2 14:26 to Dec 3 18:49). The slots
in between never ran. Because the solar wind files only hold 24 hours, 11 h 12 min of
SOLAR-1 solar wind is missing from the archive: Dec 1 07:39–14:26 and Dec 2 14:24–18:47 UTC
(672 one-minute rows; the magnetometer file is missing 07:41–14:24 and 14:23–18:47).
Every run still reported "6/6 ok", because a run only checks its own fetches, not whether
it overlaps the one before. The fixes are tracked in #8 (alert on missed runs), #9 (measure
solar wind coverage every run), #10 (skip a run when its slot already succeeded) and #11
(trigger runs on time from outside GitHub).

## What I learned
The issue was already out of date on day one. NOAA's 7-day solar wind files no longer
exist, the replacements only hold 24 hours, and the primary spacecraft changed from DSCOVR
to SOLAR-1. Confirming every URL against the live endpoint before coding is what caught it.
The second surprise was the first scheduled run starting 5 h 23 min late. GitHub schedules
are best-effort, so the design has to tolerate delays, which the twice-daily overlap does.

Git can quietly change a file's bytes on Windows by rewriting line endings, which breaks
its hash, and a `-text` rule in `.gitattributes` prevents that. I also learned that gzip
stamps a time into its output unless `mtime=0`, that the hash should be taken of the raw
bytes before compression so files can be verified later, and that actions are pinned to
commit SHAs because version tags can be moved.

The hardest and slowest part was the setup around the code, more than the code itself.
The gh login needed the `project` scope through a real terminal, auto mode blocked creating
a public repo, an empty repo needed a first commit before any PR, and labels, milestones
and issue numbers all turned out to be per repo. GFZ being unreachable also meant splitting
it into its own issue instead of blocking the PR.

# Pick a free Mac

GitHub Actions macOS runner stuck queued at "Waiting for a runner to pick up this job", or failing with "The job was not acquired by Runner of type hosted"? This GitHub Action checks recent macOS runner queue times for GitHub's Apple silicon and Intel pools, plus your own self-hosted Mac if you have one, and gives you the `runs-on` label from your list that recent builds got soonest.

Free, MIT, zero dependencies, two short files you can read before you use them.

"Free" means not busy. The action picks a label before your job starts, it doesn't reserve a runner, so a job can still wait. In our 24-hour public-repo sample from December 27 to December 28, 2026 (2,322 builds), 79% of `macos-latest` builds and 72% of `xcode-27` builds got a runner within two minutes, compared with 92% of `macos-15-intel` and 86% of `macos-26-intel`. [The live macOS runner queue numbers](https://roomier.dev/mac/github-macos-runners?from=action) update every five minutes.

## Quick start

Copy this to `.github/workflows/build.yml`:

```yaml
name: Build
on: [push, pull_request]

jobs:
  pick:
    runs-on: ubuntu-slim
    timeout-minutes: 2
    outputs:
      mac: ${{ steps.pick.outputs.mac }}
    steps:
      - id: pick
        uses: Meridian-15/pick-a-free-mac@v1
        with:
          macs: macos-latest, macos-26-intel

  build:
    needs: pick
    if: ${{ !cancelled() }}
    runs-on: ${{ needs.pick.outputs.mac || 'macos-latest' }}
    steps:
      - uses: actions/checkout@v7
      - run: xcodebuild -version   # your own steps from here
```

List only the macOS runner labels your build can run on, your favorite first. It only ever picks one of those, or [your own Mac](#your-own-mac-first) if you add it. The log says why in one sentence:

> macos-26-intel: 147 of 165 builds in the last 24 hours that asked for Intel got a Mac within two minutes, but only 13 of the last 20 builds that asked for Apple silicon.

That was a real answer on December 27, 2026, at 01:45 UTC.

## When it switches, and when it doesn't

It stays with your first choice unless recent builds clearly got another runner on your list sooner:

| Condition | What it does |
| --- | --- |
| 90% or more of recent builds got your first choice within two minutes | Stays |
| Another runner on your list beat your first choice by at least 15 percentage points | Switches to that runner |
| No answer after 2 seconds, data older than 20 minutes, or fewer than 10 recent builds | Stays |

This step never fails. With the `if:` and `||` lines above, your build still runs even if this step never finishes. It picks before a job starts, so it can't move a job that's already stuck queued: cancel that run and start a new one.

It compares chip families (Apple silicon vs. Intel), not single labels. If every label on your list is Apple silicon, it stays with the first one.

## Can your build run on an Intel macOS runner?

- **Usually yes:** Xcode 26 and older, Electron, Tauri, Rust, Go, Python, Node. Xcode on Intel can compile an Apple silicon binary too.
- **No:** Xcode 27 runs only on Apple silicon. So do tests that require Apple silicon or tools built only for arm64. Leave `macos-26-intel` off the list for those. The action then can't route around GitHub's Apple silicon queue, though [your own self-hosted Mac](#your-own-mac-first) can.
- **Need a dedicated Apple silicon Mac for private repositories?** Check whether a dedicated Mac beats GitHub's US$0.062/min for your repo with our free MIT CLI ([Meridian-15/gh-mac-minutes](https://github.com/Meridian-15/gh-mac-minutes)). Roomier rents a whole Mac mini M6 in Calgary (12 cores, 16 GB of memory, 245 GB of disk with 130 GB free, standard user without `sudo`; or run `npx -y roomier mac small --for month` / `--for day`): [US$139 a month](https://roomier.dev/mac/order?for=month&from=action) (compared with Bookingmac M4 at $140/month or [Scaleway M4-S at €169/month](https://roomier.dev/mac/scaleway-mac-mini-out-of-stock?from=action) as of January 1, 2027; [live availability across 45 providers](https://roomier.dev/mac/available-now?from=action)), [US$15 a day](https://roomier.dev/mac/order?for=day&from=action), or US$59 a week, with no upfront ID check; cancel any day and pay only for the days you had it. Day and week rentals end on their own. Monthly rentals renew until you cancel. Xcode 27.3, the iPhone simulator, CocoaPods, fastlane, Flutter, Capacitor, archiving and temporary-keychain signing all work without `sudo`, ready to build without an Apple account. When a rental ends, Roomier deletes your user account, files, apps and disk keys. macOS retains application names in a system log that cannot be erased. The next renter may see those names. Paid orders receive an automatic full refund if not delivered within 24 hours. Listed on [SuperCI](https://superci.dev/benchmarks/prices), [SaaSHub](https://www.saashub.com/roomier-dev), and [AgentDrawer](https://agentdrawer.com/tools/roomier/). In our December 30, 2026 benchmark across three open iOS apps (MIT script in [Meridian-15/ios-build-times](https://github.com/Meridian-15/ios-build-times)), the M6 ran [4 to 13x faster than GitHub's standard 3-core Mac](https://roomier.dev/mac/mac-mini-m6-vs-github-macos-runner?from=action) (NetNewsWire clean build 18 s vs 189 s three-run median on `xcode-27`: 139, 189, and 210 s, with a fourth traced run at 129 s; whole script 3 min 9 s vs 35 min 9 s; GitHub's Macs remain free for public repositories).
- **Build speed tradeoff:** This action only compares queue wait time before the job starts. GitHub's Intel macOS runners have four older cores, so compile time itself may be slower.

Only list runners that work for your workflow. If you pass a single label, it keeps that label and logs why.

## Your own Mac first

```yaml
        with:
          macs: macos-latest, macos-26-intel
          own: my-mac
          own-token: ${{ secrets.READ_RUNNERS }}
```

If [your self-hosted runner](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners) is online and idle, it gets the job. Otherwise, one of GitHub's macOS runners does. Full example: [examples/own-mac-first.yml](examples/own-mac-first.yml).

1. **Give your Mac a unique label** like `my-mac` under Settings, Actions, Runners. `self-hosted` alone could match a Linux runner.
2. **Create a read-only token** so the action can check runner status: a [fine-grained PAT](https://github.com/settings/personal-access-tokens/new) for the repository with "Administration: Read-only" (or for an organization runner, "Self-hosted runners: Read-only").
3. **Save it** as the repository secret `READ_RUNNERS`.

If two jobs start in the same second, both can pick your Mac and the second will wait for the first.

Pull requests from forks don't receive secrets, so this action won't route a fork PR to your Mac via `READ_RUNNERS`. Even so, [GitHub warns against self-hosted runners on public repositories](https://docs.github.com/en/actions/reference/security/secure-use) because a PR can modify the workflow itself.

## Where the numbers come from

Every five minutes, Roomier samples public GitHub Actions builds and measures queue wait times: [live macOS runner queue status](https://roomier.dev/mac/github-macos-runners?from=action) (raw daily history in [Meridian-15/mac-data](https://github.com/Meridian-15/mac-data)) and [free fixes when a GitHub Actions macOS job is queued](https://roomier.dev/mac/github-actions-macos-queued?from=action). It's a sample of public repositories, not official GitHub telemetry, and a fast last hour doesn't guarantee the next minute.

## Cost and privacy

- **Cost:** Free action. The `pick` job takes a few seconds on `ubuntu-slim` (free on public repos; billed as 1 Linux minute, [US$0.002](https://docs.github.com/en/billing/reference/actions-runner-pricing) as of December 2026, on private repos).
- **Privacy:** Downloads one shared public JSON file from `roomier.dev`. It never sends your repository name, workflow, or runner list to us. If you configure `own-token`, that token is sent only to GitHub's API. Server logs keep only timestamp and runner IP for 7 days ([privacy policy](https://roomier.dev/privacy?from=action)).

## Local tests

[pick.mjs](pick.mjs) decides; [index.mjs](index.mjs) fetches. No dependencies, no build step. Tests require Node.js 24 and run offline:

```sh
node --test
```

Verified on GitHub's runners on December 27, 2026: all 6 unit tests passed on Node.js 24, and the live step picked `macos-26-intel` over `macos-latest` ([run 1: 3s queue](https://github.com/Meridian-15/pick-a-free-mac/actions/runs/52095127229), [run 2: 4m queue](https://github.com/Meridian-15/pick-a-free-mac/actions/runs/52098653307)).

---

Made by [Roomier](https://roomier.dev/?from=action), Meridian 15 Ltd., Calgary, Canada. This action works without renting anything from us. Issues or questions: hello@roomier.dev.

[MIT License](LICENSE). Provided without warranty; queue data is best-effort. Not affiliated with Apple or GitHub. Mac and Xcode are trademarks of Apple Inc. GitHub is a trademark of GitHub, Inc.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
  <img src=".github/assets/logo-light.svg" alt="Milkhaus Pulse" width="420">
</picture>

### Checks from outside whether the home servers answer, and says so on Discord when they stop.

[![Runs on GitHub Actions](https://img.shields.io/badge/runs_on-GitHub_Actions-1C4A45)](#install)
[![Written in Python](https://img.shields.io/badge/language-Python-2A9D8F)](pulse.py)
[![Standard library only](https://img.shields.io/badge/dependencies-standard_library_only-B87414)](pulse.py)

[How it works](#how-it-works) · [Install](#install) · [Questions](#questions) · [Contribute](CONTRIBUTING.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/flow-dark.svg">
  <img src=".github/assets/flow-light.svg" alt="Flow of one run: if the runner cannot reach Discord it says nothing. Otherwise it probes the Minecraft server and the web map. If either answers, the failure count resets and a recovery is posted if an outage was announced. If both fail twice in a row, an outage is posted once." width="860">
</picture>

<sub>One run, as <code>pulse.py</code> does it.</sub>

</div>

A home server cannot report its own total outage: when the internet at home goes, the game servers and the Discord bot go dark together. This small repo looks from outside, on GitHub's machines, and posts to Discord, through a webhook or as a bot.

- **A real Minecraft check.** It sends a Server List Ping and needs a status answer. A relay in front of the server accepts plain connections even when the server behind it is gone.
- **Both must fail.** Minecraft and the web map have to be silent, two runs in a row.
- **Quiet when it cannot tell.** If the runner cannot reach Discord, it says nothing.
- **One message down, one message back,** the second with how long it was gone.
- **Nothing to install.** One Python file with the standard library, and one workflow.

> [!IMPORTANT]
> The workflow asks for a run every five minutes, but GitHub runs scheduled workflows only when it has room. From late November to late December 2026 the runs here were typically several hours apart. An outage can take that long, twice over, to be announced.

## How it works

`.github/workflows/pulse.yml` runs `pulse.py` and keeps its small state file, `state/pulse.json`, in the Actions cache.

| Result | What happens |
|---|---|
| The runner cannot reach Discord | Nothing. The state stays as it was |
| Minecraft or the web map answers | The failure count goes back to 0. After an announced outage, the recovery is posted |
| Both fail, first time | The failure is counted, nothing is posted |
| Both fail again | The outage is posted, once |

An HTTP answer below 500 counts as alive, so a "not found" page still means something is there.

A scheduled run in the first two hours (UTC) of the 1st of a month also commits the date to [STATUS.md](STATUS.md). GitHub switches off scheduled workflows in a public repo after 60 days without activity, and this commit is meant to prevent that. It only happens if a run falls in those two hours.

## Install

To set it up, or to point it at other servers:

1. Turn on Actions in the repo.
2. In `pulse.py`, change `MC_HOST`, `MC_PORT`, `WEB_URL` and the two messages.
3. Under **Settings → Secrets and variables → Actions**, add one of these:

| Secret | Meaning |
|---|---|
| `DISCORD_WEBHOOK_URL` | Preferred: a channel webhook. Used alone if set |
| `DISCORD_BOT_TOKEN` and `DISCORD_CHANNEL_ID` | Otherwise: post as a bot |

4. Start the `pulse` workflow once by hand and read its log. It shows `minecraft: up` or `DOWN` and `web: up` or `DOWN`.

Without any secret, a run that would post prints the message in its log instead.

## Questions

<details>
<summary><b>Only the web map is down. Why no message?</b></summary>
<br>

On purpose. The message says the whole home is offline, so both probes have to fail.
</details>

<details>
<summary><b>Does it restart or fix anything?</b></summary>
<br>

No. It only looks and tells.
</details>

<details>
<summary><b>What if posting to Discord fails?</b></summary>
<br>

The run fails and the state is not updated, so a later run tries again.
</details>

<details>
<summary><b>The runs stopped. Why?</b></summary>
<br>

GitHub may have switched off the schedule. Open the Actions tab and turn the `pulse` workflow on again.
</details>

## Contribute

Bug reports and ideas are welcome as [issues](https://github.com/Memeslamic-Enterprises/milkhaus-pulse/issues/new/choose). Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Found a security problem? See [SECURITY.md](SECURITY.md).

## License

There is no license yet, so ask before you reuse it.

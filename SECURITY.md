# Security

## Report a problem

Use **Report a vulnerability** on the repo's Security tab. If that button is not there, open an issue that only asks for a private way to reach us, with no details. Never send a real webhook address or token.

## Supported versions

Only the newest state of `main` runs.

## What it touches

- **Secrets:** a Discord webhook, or a bot token and channel ID, read from Actions secrets. They are not written to the state file.
- **Network:** the Discord API, the watched Minecraft server and web address.
- **Write access:** the workflow has `contents: write` for the monthly `STATUS.md` commit.
- **Public logs:** run logs of a public repo can be read by anyone. They show whether the servers answered and the Minecraft player count. Without secrets they also show the message.

If a webhook or token leaks, delete or reset it in Discord first, then tell us.

# Contributing to Milkhaus Pulse

Thanks for helping. By taking part you agree to the [code of conduct](CODE_OF_CONDUCT.md).

> [!IMPORTANT]
> This repo is public, and its `main` branch is what runs on the schedule. Never commit a webhook address, a token or a channel ID. They belong in Actions secrets.

## Report a bug or an idea

[Open an issue](https://github.com/Memeslamic-Enterprises/milkhaus-pulse/issues/new/choose).

## Change code

1. **Open an issue first.**
2. **Branch from `main`:** `git switch -c yourname/short-topic`.
3. **Keep it small:** standard library only, one script, one workflow.
4. **Check it offline** as below and open a pull request into `main`.

## Checks

There is no test suite. Running `python3 pulse.py` contacts the real servers, and posts if the secrets are set in your shell and the outage rule is met. To test the rules without that, run this from an empty folder (it writes `state/pulse.json` there):

```python
import sys; sys.path.insert(0, "/path/to/milkhaus-pulse")
import pulse
pulse.web_alive = lambda url: (url == pulse.CONTROL_URL, "fake")  # Discord answers, the web map does not
pulse.minecraft_alive = lambda host, port: (False, "fake")
pulse.post_to_discord = print
pulse.main(); pulse.main()  # the second run prints the outage message
```

At least check that the file still compiles:

```sh
python3 -m py_compile pulse.py
```

Leave `STATUS.md` alone. The workflow writes it.

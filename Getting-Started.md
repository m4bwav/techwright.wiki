New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The plugin, as in [Install](#install) below. Nothing else is needed.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

In Claude Code:

<!-- outputs: skip (Claude Code commands, not script output) -->
```text
/plugin marketplace add m4bwav/techwright
/plugin install techwright@techwright
```

The script needs Python 3.9 or later and nothing else (standard library only). The checks are written for Windows; see [What runs off Windows](#what-runs-off-windows).

## Ask in plain words

Once installed, ask Claude Code things like:

- "my PC is slow"
- "Wi-Fi keeps dropping", "is it my router or the ISP"
- "secure my router"
- "are my backups good"
- "is my drive dying"
- "what laptop should I buy", "set up a home server"

The skill picks the reference for the request (troubleshooting, network, backup, buying, homelab), runs the matching `tech.py` command, and reports a one-line verdict, the findings with `STOP` lines first, the next safe step, and what needs your yes.

## Run the script yourself

From the plugin folder:

```sh
python scripts/tech.py net
python scripts/tech.py disk
python scripts/tech.py backup
python scripts/tech.py health
```

Add `--json` to any command for machine-readable output. [Commands](Commands) shows each one's output.

Probes that need an administrator shell are not run. They are listed under `admin_needed` so you can rerun as admin if you want them:

```text
admin_needed:
  - reliability counters (temperature, wear, errors): rerun as admin
```

## What runs off Windows

| Command | Windows | Other systems |
|---|---|---|
| `net` | runs | prints `error: net: only Windows is supported so far`, exit 1 |
| `disk` | free space on every drive letter, physical disk health | free space on `/` only |
| `backup` | File History, OneDrive, system image, your `--target`s | only your `--target`s and the restore test |
| `health` | runs | `error: health: only Windows is supported so far`, exit 1 |

```text
$ python scripts/tech.py net
error: net: only Windows is supported so far
exit 1
```

On other systems the skill walks the same steps by hand from its references.

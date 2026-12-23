<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tech.py` 0.1.3, printed from the tool's own help.

| command | what it does |
|---|---|
| [`net`](#net) | Wi-Fi link, gateway, internet and DNS, one after another, and where it breaks |
| [`disk`](#disk) | physical disk health, reliability counters and free space |
| [`backup`](#backup) | the 3-2-1 table of your copies; a restore test into a temporary folder |
| [`health`](#health) | critical events of seven days, Defender, and what to look at next |

## net

Wi-Fi link, gateway, internet and DNS, one after another, and where it breaks

<details><summary>Usage and options</summary>

```text
usage: tech.py net [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## disk

Physical disk health, reliability counters and free space

<details><summary>Usage and options</summary>

```text
usage: tech.py disk [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## backup

The 3-2-1 table of your copies; a restore test into a temporary folder

<details><summary>Usage and options</summary>

```text
usage: tech.py backup [-h] [--json] [--target TARGET] [--restore-test FILE] [--original FILE]

options:
  -h, --help           show this help message and exit
  --json
  --target TARGET      a backup location you keep yourself (counted as a copy)
  --restore-test FILE  a file inside the backup to restore to temp
  --original FILE      the same file on this PC, to compare hashes
```

</details>

## health

Critical events of seven days, Defender, and what to look at next

<details><summary>Usage and options</summary>

```text
usage: tech.py health [-h] [--json]

options:
  -h, --help  show this help message and exit
  --json
```

</details>

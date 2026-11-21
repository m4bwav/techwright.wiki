## Will it change anything on my PC?

No. `tech.py` only reads: it runs `netsh`, `ipconfig`, `ping` and read-only PowerShell queries. The one file it writes is the restored copy in a new folder under your temp folder during `backup --restore-test`. Fixes are printed as steps and run only after you say yes.

## Why are temperature and wear `None`?

Windows gives the disk reliability counters only to an administrator shell. `tech.py` does not ask for elevation; it lists the probe under `admin_needed`. Run the terminal as administrator and run `disk` again if you want them.

## My backup drive is not counted

`backup` sees File History, OneDrive, and system images that `wbadmin` lists (which also needs admin). A drive you copy to by hand, a NAS or a cloud backup app is invisible to it: name it with `--target`. Then prove it with `--restore-test`, since a declared target is not checked.

## Why does OneDrive count as off-site but come with a warning?

It is a copy in the cloud, so it counts for the off-site part of 3-2-1. Sync is not a backup, though: a deleted or encrypted file syncs too. Count it only after you have checked that its version history or recycle bin can bring a file back.

## The verdict says `ok` but my Wi-Fi is bad

The verdict is about whether traffic gets through. A weak signal (under 40%) or loss to your own router adds advice lines without changing the verdict. Read the advice.

## Does it work on a Mac or Linux?

`net` and `health` print a "not supported" error and exit 1. `disk` shows free space on `/` and `backup` counts only your `--target`s and runs the restore test. The skill walks the other checks by hand. See [Getting started](Getting-Started#what-runs-off-windows).

## My Windows is not in English

`net` parses the English labels of `netsh` and `ipconfig` output (`State`, `Signal`, `Default Gateway`, `IPv4 Address`). Not tested on other display languages; expect `no-link` there even when the network works.

## Where did the restored file go?

Into a new folder named `techwright-restore-` plus random letters under your temp folder. The path is in `restored_to`. It is left there so you can open it; delete it when you are done.

## Is it a replacement for a repair shop?

No. The skill stops and tells you to take it in for a burning smell, a swollen battery, liquid damage, a clicking drive with no backup, repeated fatal hardware errors, or a laptop under warranty that would need opening.

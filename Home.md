techwright is an agent plugin for home tech support: computers, Wi-Fi and gadgets. It has one skill, `techwright`, and one standard-library script, `scripts/tech.py`, that only reads the machine. These pages describe version 0.1.1.

## What it does

- Takes a symptom ("my PC is slow", "Wi-Fi keeps dropping") to a likely cause, cheapest safe check first, with a plain "take it in" stop for a swollen battery, a burning smell, liquid damage or a clicking drive with no backup.
- Diagnoses Wi-Fi and internet problems with one ladder: link, router, internet, DNS.
- Hardens a home router from the CISA checklist.
- Checks backups against 3-2-1 and restores one file to prove a backup works.
- Reads drive and system health: disk status, free space, the last week's critical events, Defender.
- Gives buying advice with an as-of date and a source on every price, and a safe beginner homelab path.

It changes nothing on its own. Every fix (a Winsock reset, `chkdsk /f`, a driver rollback, a router setting) is printed as a step and run only after you say yes.

Not for account or device security (shieldwright), appliances (fixwright) or AI server pools (labwright).

## Pages

- [Getting started](Getting-Started): install, first commands.
- [Commands](Commands): every `tech.py` command and option, with sample output.
- [Command list](Command-List): every command of `tech.py` 0.1.3 with its options, from the tool's own help.
- [How verdicts are reached](How-Verdicts-Are-Reached): the network ladder, the disk and backup rules, the known events.
- [Recipes](Recipes): common jobs, step by step.
- [FAQ](FAQ)
- [Versions and upgrading](Versions-and-Upgrading)
- [Development](Development): tests, evals, how the plugin is laid out.

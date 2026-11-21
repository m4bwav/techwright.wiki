Each recipe works by asking Claude Code in plain words; the commands are what the skill runs, so you can run them yourself too.

## Is it my Wi-Fi, my router or the ISP?

```sh
python scripts/tech.py net
```

Read the verdict: `local-network` means power-cycle the router (30 seconds off) and check the cable or Wi-Fi; `isp` means check the modem lights and the ISP's outage page before changing any setting; `dns` means restart the router or set DNS on the router. Run it once near the router and once where the trouble is: a clean run near the router and a weak signal far away points at coverage, not the ISP.

## Prove a backup works

Pick a file you care about that is in the backup and still on the PC:

<!-- snippets: skip (example paths; the same command runs with fixture paths on the Commands page) -->
```sh
python scripts/tech.py backup --target E:\Backup --restore-test "E:\Backup\Documents\budget.xlsx" --original "C:\Users\you\Documents\budget.xlsx"
```

`pass` proves the backup gives the file back intact. `differs` means the restored copy is fine but you have changed the original since the backup ran. `fail` (exit 2) means the file is not there: the backup is not covering what you thought.

## A slow PC

Ask "my PC is slow". The skill runs `health` and `disk` and follows the troubleshooting order: a drive under 10% free, a process hogging Task Manager, too many startup apps, a hard disk as the system drive, heat. It asks before any repair (SFC, DISM, `chkdsk`).

## Random restarts

`health` lists Kernel-Power 41 (power or heat), WHEA errors (hardware) and disk 7 or 153 (the drive). On a laptop it adds the battery report step:

<!-- outputs: skip (a command the user runs, printed by health as a next step) -->
```text
powercfg /batteryreport /output %TEMP%\battery.html
```

That command writes one HTML report comparing design capacity with full-charge capacity.

## Secure a home router

Ask "secure my router". The skill walks the CISA home-router checklist from its network reference: automatic firmware updates (replace a router that no longer gets them), a new admin username and password, WPA3 (WPA2-AES for a device that cannot do WPA3), WPS, UPnP and remote management off unless something needs them, the router firewall on, and guests and smart-home devices on a guest or IoT network. Make sure you know the admin password before anything is changed. Router settings change only with your yes, and you make them in the router's own page.

## Before you buy

Ask "what laptop should I buy" with a budget and use. Prices come back with an as-of date and a source; the skill does not quote prices from memory.

# NOEDRhost

Forensic triage commands for Windows, Linux and macOS hosts that have no EDR agent. Each command comes with what it collects and what to look for. You can copy single commands, or download one collection script that runs your picks, logs every step and hashes the evidence.

Live page: https://harshadodderi.github.io/NOEDRhost/

The whole tool is one file, `index.html`. It has no dependencies and makes no network requests, so you can copy it to a USB stick and open it offline on an analysis machine.

## What is in it

| OS | Commands | Covers |
| --- | --- | --- |
| Windows | 114 | System and time, processes (hashes, signatures, DLLs, named pipes), network (with owning process, IOC checks, proxy, port forwarding, firewall), accounts and sessions, persistence (Run keys, services, scheduled tasks, WMI subscriptions, Winlogon, IFEO, LSA, BITS, PowerShell profiles), drivers, Defender and security settings, targeted event queries (logons, account changes, new services, log clears, script blocks, RDP, Sysmon), full EVTX exports, Prefetch, Amcache, registry hives, file hunting |
| Linux | 66 | System, processes (deleted binaries, hashes, LD_PRELOAD), sockets and IOC checks, accounts, sudo and SSH, auth logs and journal, cron, systemd, ld.so.preload, shell startup files, PAM, kernel modules, SUID, capabilities, immutable files, web shells, package integrity, containers |
| macOS | 54 | System, processes and code signatures, network and sharing, launch agents and daemons, background items, configuration profiles, extensions, cron and login hooks, accounts and SSH keys, unified log queries and log archive, Gatekeeper, SIP, FileVault, XProtect, quarantine downloads, TCC permissions, file hunting |

Commands tagged **Quick triage** (43 on Windows) give you a fast first pass.

## How to use it

1. Open the page and pick the operating system at the top.
2. In **Settings**, set the output folder. Use external media where you can, so you write as little as possible to the host.
3. Add your IOCs: IP addresses, domains and SHA256 hashes. Defanged values such as `1[.]2[.]3[.]4` are accepted. Invalid values are ignored and shown, so nothing malformed reaches a command.
4. Set the lookback window in days. Event log, journal and file-change queries use it.
5. Pick commands with **Add quick triage**, **Select section** or the per-command checkbox. Search with `/`.
6. Download the script and run it:

   Windows, from an elevated PowerShell window:

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File .\noedr_windows.ps1
   ```

   Linux or macOS:

   ```bash
   sudo bash ./noedr_linux.sh
   ```

You can also download a commented `.txt` list, or copy commands one at a time.

## What the script does

- Creates the output folder and stops if it cannot.
- Warns if it is not running elevated or as root.
- Runs every step even if an earlier one fails, and times each one.
- Writes `00_collection_log.txt` with START, DONE, WARN and FAILED lines in UTC, and `00_errors.txt` (Linux and macOS) with stderr per step.
- On Windows, CMD steps run through a temporary `.cmd` file in the output folder, so quoting is never altered by PowerShell.
- Ends with `zz_manifest_sha256` listing the SHA256 of every evidence file.

## Tags

- **Quick triage:** a fast first pass.
- **Admin / Root:** needs an elevated prompt or root. Without it the output is incomplete.
- **Heavy scan:** a full-disk walk or a large export. It can take a long time.
- **Creates folder or archive:** writes a folder or archive, not only a text file.
- **Add IOC:** needs IOC values in Settings before the command can be built.

## Notes

- The page never runs commands. Its Content Security Policy blocks all network connections.
- Settings and your selection are saved in this browser's local storage only. **Reset settings and selection** clears them.
- Test commands on a lab machine before relying on them in an investigation.
- Collecting from a live host always changes some state. Record what you ran and when (the script log does this).
- macOS quarantine, TCC and some log queries need Full Disk Access for the terminal.
- Modern macOS often logs host names as `<private>`, so no IOC domain hit there is not proof of absence.
- Windows UDP listings do not show remote peers. Use firewall or packet data for that.
- Windows event queries return nothing if the matching audit policy is off. Check the audit policy output first.
- The default IOC IP is `188.166.101.148` (SaltySpider / Sality example). Replace it with your own list.

## Fonts

The page embeds Plus Jakarta Sans under the SIL Open Font License 1.1. The full license text is at the end of `index.html`.

## License

No license.

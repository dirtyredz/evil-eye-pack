---
id: dk-b4c2d47b
type: bug
created: 2026-11-12
status: done
since: 2026-11-12
area:
priority: P1
rank: zzzzzw
parent:
fixes: []
blocked_by: []
relates: []
---
# World-server boot schedule runs as David/Interactive and won't fire at ANU boot (cd-ci autologon)

Found 2026-11-12 by the anu-mcp lead, read-only.

Command Deck schedule `evil-eye-anu-world-server-boot` (project evil-eye-pack, revision 2) runs as principal anu-david-interactive / profile anu-default: powershell -File G:\evil-eye-pack-ci\server\ctl\server-ctl.ps1 -Op Start -Priority BelowNormal, on a boot trigger with a 1-minute delay.

ANU's Winlogon auto-logs on cd-ci (AutoAdminLogon=1, DefaultUserName=cd-ci), so David has no interactive session at boot. A David/Interactive boot task therefore will NOT fire, and the world server won't come back after an ANU reboot. The task was created 2026-11-10, after the last boot, so it has never been tested by a real boot.

Fix: recreate the schedule with a principal that runs without a logged-on user. Use anu-system (as the Ollama boot start now does), or David/S4U if Command Deck offers one (Plex uses David/S4U). Check server-ctl.ps1 works under that identity (paths, Java, permissions on G:\evil-eye-pack-ci), then delete the old schedule. Don't reboot ANU, and don't restart the server while players are online.

## Resolution (2026-11-12)

- Read-only check: server-ctl.ps1 / server-process.ps1 use absolute paths only (Java C:\Tools\evil-eye-pack\temurin-21, node C:\Tools\evil-eye-pack, server G:\evil-eye-pack-ci\server); no per-user paths. NT AUTHORITY\SYSTEM has (F) on G:\evil-eye-pack-ci\server, ctl\rcon.secret and C:\Tools\evil-eye-pack. No script change.
- Created Command Deck schedule `evil-eye-anu-world-server-boot-system` (operationId eep-worldboot-system-create-01; principal and profile anu-system; same command; boot trigger, 60 s delay) and resumed it (operationId eep-worldboot-system-resume-01, revision 2). Deleted `evil-eye-anu-world-server-boot` (operationId eep-worldboot-david-delete-01, revision 3).
- ANU: `\CommandDeck\Managed\Schedule-3890d4000545c6870d93faaacc9b92fd` State=Ready, UserId=SYSTEM, LogonType=ServiceAccount, MSFT_TaskBootTrigger Delay=PT1M. Old task Schedule-84a20dbd... removed.
- Not yet proven by a real reboot (none performed by design). World server pid 21872 untouched, 0 players at check.

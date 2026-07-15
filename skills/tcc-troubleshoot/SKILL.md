---
name: tcc-troubleshoot
description: Fix macOS TCC permission issues — "Operation not permitted" on Removable Volumes (/Volumes/*), USB drives, External disks, despite Full Disk Access being granted. Use when claude/codex/any process gets EPERM on /Volumes/ paths. Tested on macOS Tahoe 26.4.1.
---

# /tcc-troubleshoot — Fix macOS TCC Permission Issues

## When to use

Triggered when user reports any of:
- "Operation not permitted" reading USB/external disk (e.g., `/Volumes/work`)
- Can read `~/Documents` but not `/Volumes/*`
- Toggled Full Disk Access ON, restarted process, **still blocked**
- macOS Sequoia 15+ / Tahoe 26+ specifically (newer TCC)

## Quick fix (90% of cases)

```bash
tccutil reset SystemPolicyRemovableVolumes
```

Then **retest immediately**:
```bash
ls /Volumes/work
```

หลัง reset → macOS ไม่มี cached deny → fallback ไป FDA grant → ผ่าน

## Root cause (why this happens)

1. macOS Tahoe 26 / Sequoia 15+ แยก **"Removable Volumes"** เป็น TCC category **แยกจาก FDA**
2. FDA grant ครอบ `~`, `/Applications`, system folders — **ไม่ครอบ** `/Volumes/*`
3. App ที่ launch ก่อน toggle ON → cache "denied" decision ตอน launch
4. macOS update / volume remount / Time Machine restore → TCC อาจ reset/corrupt → leave cached deny

## Decision tree

```
"Operation not permitted" บน /Volumes/*
        │
        ├── ls ~/Documents ได้ → FDA ทำงาน
        │       └── ใช้ tccutil reset SystemPolicyRemovableVolumes
        │
        ├── ls ~/Documents ไม่ได้ → FDA toggle ปิด
        │       ├── System Settings → Privacy & Security → Full Disk Access
        │       ├── ติ๊ก ON ของ binary (claude.exe / codex / etc.)
        │       └── Restart process (อาจต้อง respawn pane / restart app)
        │
        └── ติ๊ก ON แล้วแต่ process ยังเข้าไม่ได้ → cache from launch time
                └── Restart process — claude: `tmux respawn-pane -t <pane> -k`
```

## TCC service identifiers (for tccutil reset)

| Service | ครอบคลุม |
|---------|---------|
| `SystemPolicyAllFiles` | Full Disk Access |
| `SystemPolicyRemovableVolumes` | USB / external drives ที่ /Volumes/* |
| `SystemPolicyNetworkVolumes` | Network mounts (SMB/AFP/NFS) |
| `SystemPolicyDesktopFolder` | Desktop |
| `SystemPolicyDocumentsFolder` | Documents |
| `SystemPolicyDownloadsFolder` | Downloads |
| `Camera` | กล้อง |
| `Microphone` | ไมค์ |
| `Photos` | Photos library |
| `Accessibility` | ควบคุม app อื่น |

**Usage:**
- `tccutil reset <Service>` — reset ทุก app
- `tccutil reset <Service> <bundle-id>` — reset app เดียว (รู้ bundle-id)

## Diagnostic commands

```bash
# 1. Confirm macOS version
sw_vers

# 2. Test FDA in isolation
ls ~/Documents | head -3

# 3. Test removable volume
ls /Volumes/<your-mount>

# 4. Which binary is running
which claude
readlink -f $(which claude)

# 5. Volume mount info (look for weird flags)
mount | grep -i <mount-name>

# 6. Test fresh process (rule out per-process cache)
node -e "console.log(require('fs').readdirSync('/Volumes/work').slice(0,5))"
```

## Side effect of reset

`tccutil reset` affects **all apps** for that service. After reset:
- App อื่นที่เคยได้สิทธิ์ → เด้ง prompt ใหม่ตอน access ครั้งหน้า (or fallback to default)
- Usually fine — just answer prompts when they appear

## Alternative when reset doesn't work

If reset doesn't fix:

1. **Files and Folders sub-toggles** (macOS specific)
   - System Settings → Privacy & Security → **Files and Folders**
   - Click app entry → check sub-toggles for "Removable Volumes" / "External Volumes"
   - Some macOS versions show this differently

2. **External Volumes top-level category** (newer macOS)
   - System Settings → Privacy & Security → look for top-level "**Removable Volumes**" or "**External Volumes Access**" row
   - Add app explicitly

3. **Add to TCC.db directly** (advanced)
   - Requires Terminal with FDA
   - `sqlite3 ~/Library/Application\ Support/com.apple.TCC/TCC.db`
   - Don't recommend unless you know what you're doing

4. **Bypass — clone repo to internal disk**
   - Instead of fighting TCC, clone repo from origin to `~/somewhere/` (not `/Volumes`)
   - No TCC issues for internal disk paths

## Verified working

- 2026-05-21, macOS Tahoe 26.4.1 build 25E253
- claude.exe (Claude Code) + Codex unable to read `/Volumes/work` despite FDA ON
- `tccutil reset SystemPolicyRemovableVolumes` → instant fix, no restart needed
- Confirmed by: `ls /Volumes/work/...` returned files after reset

## Related skills

- `/awaken` — Oracle setup (may need TCC for ψ vault)
- `/incubate` — Adding projects (may need TCC for source paths)

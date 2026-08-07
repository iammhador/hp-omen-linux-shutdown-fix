# HP OMEN Linux Clean Shutdown Fix (via rEFInd + Windows)

> **Device:** HP OMEN 16 (also applicable to Lenovo, ASUS Gaming series with similar ACPI issues)
> **Boot Manager:** rEFInd
> **Linux Distro:** Fedora (applies to any Linux distro on this hardware)
> **Status:** Working and verified in production use (tested over multiple weeks, including a Fedora 43 → 44 upgrade)

---

## 📋 Table of Contents

- [The Problem](#the-problem)
- [Root Cause](#root-cause)
- [The Solution](#the-solution)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Implementation](#implementation)
  - [Phase 1: Windows Side](#phase-1-windows-side)
  - [Phase 2: Linux Side](#phase-2-linux-side)
  - [Phase 3: Make It Self-Healing](#phase-3-make-it-self-healing)
- [Full Flow Diagram](#full-flow-diagram)
- [rEFInd Auto-Restore Service](#refind-auto-restore-service)
- [Known Failure Modes (Read This)](#known-failure-modes-read-this)
- [Hide GRUB Menu (Optional)](#hide-grub-menu-optional)
- [Troubleshooting](#troubleshooting)
- [Reverting Everything](#reverting-everything)
- [Why efibootmgr Doesn't Work](#why-efibootmgr-doesnt-work)
- [Hardware Info](#hardware-info)

---

## The Problem

On HP OMEN 16 (and similar gaming laptops), shutting down from Linux does not fully power off the hardware. Specifically:

- The shutdown animation completes and the screen goes dark
- But the **GPU, fans, and background processes keep running**
- The system stays in a half-on state, generating heat silently
- This is because Linux triggers **ACPI S3** (suspend) instead of **ACPI S5** (full power off)
- Windows shuts down cleanly (S5 works fine from Windows)
- This affects **all Linux distributions** on this hardware — not just Fedora

---

## Root Cause

HP OMEN's firmware has a known ACPI implementation issue where the `shutdown` syscall from Linux does not correctly trigger the S5 power state. This is a hardware/firmware-level problem that cannot be fixed from Linux alone.

Additionally, HP OMEN (and many gaming laptops from HP, Lenovo, ASUS) have **firmware-level EFI boot entry protection**, which means:
- Tools like `efibootmgr` cannot reliably create persistent boot entries
- `BootNext` EFI variable is often ignored or cleared by the firmware
- Any "unknown" EFI entries get deleted on every boot

---

## The Solution

Since Windows shuts down cleanly (S5), we route the shutdown **through Windows**:

1. A **special key** (the AI button / `KEY_PROG2`) is bound to a script
2. The script modifies `refind.conf` to instantly boot Windows and creates a **flag file** on the EFI partition
3. On Windows startup, a **SYSTEM-level task** checks for the flag file
4. If flag exists → **verify and repair** `refind.conf` → only then delete flag → shut down cleanly
5. If no flag → do nothing (normal Windows use is unaffected)

This whole scheme depends on Windows actually doing a **cold boot** every time it starts — see [Prerequisites](#prerequisites) for why this matters more than it sounds.

---

## How It Works

```
[Special Key Pressed from Fedora]
          ↓
Linux script runs:
  - Modifies refind.conf → timeout -1, default_selection "Windows"
  - Creates flag file at /boot/efi/EFI/refind/shutdown_flag
  - Reboots system
          ↓
rEFInd reads modified config → instantly boots Windows (no menu shown)
          ↓
Windows boots (COLD BOOT REQUIRED — see Prerequisites)
          ↓
SYSTEM task fires at boot (before login screen)
          ↓
    ┌───────────────────────────────────────┐
    │  Flag file exists?                     │
    │  YES → Fix refind.conf                 │
    │      → Verify the fix actually worked  │
    │        ├─ Verified   → delete flag     │
    │        │              → shutdown /s    │
    │        └─ Not verified → KEEP flag     │
    │                          (retry next   │
    │                           boot instead │
    │                           of losing it) │
    │  NO  → Do nothing (normal session)     │
    └───────────────────────────────────────┘
          ↓
Clean S5 power off ✅
Next boot: rEFInd shows normally, Fedora is default ✅
```

---

## Prerequisites

- rEFInd boot manager installed and working
- Dual boot: Linux (Fedora) + Windows
- EFI partition mounted at `/boot/efi`
- `refind.conf` located (find it with: `find /boot/efi -name "refind.conf"`)
- The special key identified (AI button = `KEY_PROG2`, keycode 149)
- GNOME desktop environment

### ⚠️ Disable Windows Fast Startup — this is not optional

This entire scheme relies on a **Windows boot trigger** (`<BootTrigger />` in Task Scheduler) to fire the shutdown-check task. Windows' "Fast Startup" feature does **not** perform a real cold boot on power-on in the normal case — it resumes the kernel session from a hibernation image instead. When that happens, **the boot trigger never fires**, the task never runs, and the "clean shutdown" step silently never happens. This is the single most common cause of "it works... sometimes" with this setup.

Check whether it's enabled:
```powershell
Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Power" -Name HiberbootEnabled
```
`HiberbootEnabled : 1` means it's on. Disable it (this also disables Hibernate, which is fine — you don't need it for this setup):
```powershell
powercfg /h off
```
Confirm:
```powershell
powercfg /a
```
"Fast Startup" and "Hibernate" should no longer appear in the available sleep states list.

> If you skip this step, everything below will *mostly* work, and you will not be able to tell why it occasionally doesn't.

### Verify Your Setup

```bash
# Find your refind.conf location
find /boot/efi -name "refind.conf"

# Find your special key keycode
sudo libinput debug-events
# Press the key and note the keycode

# Check EFI partition
findmnt /boot/efi

# Check your username
whoami
```

---

## Implementation

> ⚠️ **Important:** Set up the **Windows side first**, verify it works, then set up the Linux side. This prevents getting locked out.

---

### Phase 1: Windows Side

Boot into Windows normally from rEFInd. Once on the desktop:

#### Step 1 — Create the Batch Script

1. Press `Win` → search **Notepad** → **Right click → Run as administrator**
2. Paste the following content.

This version is hardened compared to a naive first pass — it **logs everything**, and critically, it only deletes the flag file **after confirming the fix actually took**. A naive version that deletes the flag first and fixes the config second can permanently lose track of a broken config if anything interrupts it mid-run (power loss, a locked file, a corrupted ESP entry) — the flag is gone, so nothing ever retries, and you're stuck with a broken `refind.conf` and no way for the script to know it needs to fix it.

```bat
@echo off
set LOGFILE=C:\shutdown_check.log
echo [%date% %time%] Task started >> %LOGFILE%

mountvol B: /S
if not exist "B:\EFI" (
    echo [%date% %time%] ERROR: mount failed >> %LOGFILE%
    goto :end
)

if exist "B:\EFI\refind\shutdown_flag" (
    if exist "B:\EFI\Microsoft\Boot\refind.conf" (
        powershell -Command "(Get-Content 'B:\EFI\Microsoft\Boot\refind.conf') -replace 'timeout -1','timeout 10' -replace 'default_selection .Windows.','default_selection \"Fedora\"' | Set-Content -Encoding ASCII 'B:\EFI\Microsoft\Boot\refind.conf'"
        findstr /C:"timeout 10" "B:\EFI\Microsoft\Boot\refind.conf" >nul
        if errorlevel 1 (
            echo [%date% %time%] ERROR: fix did not verify, flag kept for retry >> %LOGFILE%
            mountvol B: /D
            goto :end
        ) else (
            echo [%date% %time%] refind.conf fixed and verified >> %LOGFILE%
            del "B:\EFI\refind\shutdown_flag"
        )
    ) else (
        echo [%date% %time%] ERROR: refind.conf missing, flag kept for retry >> %LOGFILE%
        mountvol B: /D
        goto :end
    )
    mountvol B: /D
    shutdown /s /t 5
) else (
    echo [%date% %time%] no flag found >> %LOGFILE%
    mountvol B: /D
)

:end
echo [%date% %time%] Task finished >> %LOGFILE%
```

> ⚠️ **Note:** The `-replace 'default_selection .Windows.'` uses regex dots instead of literal quotes. This avoids PowerShell quote escaping issues that cause `default_selection "Fedora"` to be written as `default_selection Fedora"` (missing opening quote), which breaks rEFInd. `-Encoding ASCII` on `Set-Content` avoids a mismatched encoding (e.g. UTF-8 with BOM) confusing rEFInd's minimal EFI-mode config parser.

3. Save as `C:\shutdown_check.bat`
   - File → Save As
   - Location: `C:\`
   - Filename: `shutdown_check.bat`
   - Save as type: **All Files (\*.\*)** ← Important!

#### Step 2 — Verify the Batch Script

Open File Explorer → go to `C:\` → confirm `shutdown_check.bat` exists.

You can also test it directly without waiting for a real trigger, once you're in an elevated PowerShell:
```powershell
C:\shutdown_check.bat
Get-Content C:\shutdown_check.log
```
With no flag file present, you should see `no flag found` logged and nothing else happen. This confirms the script itself runs without errors before you wire it into Task Scheduler.

#### Step 3 — Create Task Scheduler Task

1. Press `Win + R` → type `taskschd.msc` → Enter
2. In right panel, click **"Create Task"** (NOT "Create Basic Task")

**General tab:**
- Name: `Linux Shutdown Task`
- ✅ Check **"Run with highest privileges"**
- Click **"Change User or Group"** → type `SYSTEM` → click **Check Names** → click OK
  - Should show `NT AUTHORITY\SYSTEM`

**Triggers tab:**
- Click **New**
- Begin the task: **"At startup"**
- Click OK

**Actions tab:**
- Click **New**
- Action: **"Start a program"**
- Program/script: `C:\shutdown_check.bat`
- Click OK

**Conditions tab:**
- ❌ Uncheck **"Start the task only if the computer is on AC power"**
- ❌ Uncheck **"Stop if the computer switches to battery power"** if present — on a laptop, being on battery is the normal state, and this setting can silently kill the task mid-run

Click **OK** to save.

#### Step 4 — Verify Task in PowerShell

Open **PowerShell as Administrator** and run:

```powershell
# Verify task exists
Get-ScheduledTask -TaskName "Linux Shutdown Task" | Select-Object TaskName, State

# Verify it runs as SYSTEM
Get-ScheduledTask -TaskName "Linux Shutdown Task" | Select-Object -ExpandProperty Principal

# Verify trigger is At Startup (should show MSFT_TaskBootTrigger)
(Get-ScheduledTask -TaskName "Linux Shutdown Task").Triggers.CimClass.CimClassName
```

Expected outputs:
```
TaskName             State
--------             -----
Linux Shutdown Task  Ready

UserId    : SYSTEM
RunLevel  : Highest

MSFT_TaskBootTrigger
```

#### Step 5 — Test Windows Side (Dry Run)

In PowerShell as Administrator, create a fake flag and test the script:

```powershell
# Create fake flag file
mountvol B: /S
echo test > "B:\EFI\refind\shutdown_flag"
mountvol B: /D

# Run the bat manually
C:\shutdown_check.bat
Get-Content C:\shutdown_check.log
```

If it starts shutting down, **immediately run** `shutdown /a` to cancel.

If it ran correctly, the flag file will be gone, `refind.conf` will show `timeout 10` / `default_selection "Fedora"`, and the log will say `refind.conf fixed and verified`.

✅ Windows side is ready. Boot back into Fedora normally.

---

### Phase 2: Linux Side

Boot into Fedora normally from rEFInd.

#### Step 1 — Create the Script

```bash
sudo -i

cat > /usr/local/bin/win-shutdown.sh << 'EOF'
#!/bin/bash

REFIND_CONF="/boot/efi/EFI/Microsoft/Boot/refind.conf"
FLAG_FILE="/boot/efi/EFI/refind/shutdown_flag"

# Modify refind.conf to boot Windows instantly
sed -i 's/^timeout .*/timeout -1/' "$REFIND_CONF"
sed -i 's/^default_selection .*/default_selection "Windows"/' "$REFIND_CONF"

# Create flag file on EFI partition
touch "$FLAG_FILE"

sleep 1
systemctl reboot
EOF

chmod +x /usr/local/bin/win-shutdown.sh
```

Verify:
```bash
cat /usr/local/bin/win-shutdown.sh
```

#### Step 2 — Create Systemd Service

```bash
cat > /etc/systemd/system/win-shutdown.service << 'EOF'
[Unit]
Description=Windows Shutdown via EFI Flag

[Service]
Type=oneshot
ExecStart=/usr/local/bin/win-shutdown.sh

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
```

Verify:
```bash
cat /etc/systemd/system/win-shutdown.service
```

#### Step 3 — Configure Sudoers

Replace `<your-username>` with your actual username (check with `whoami`):

```bash
cat > /etc/sudoers.d/win-shutdown << 'EOF'
<your-username> ALL=(ALL) NOPASSWD: /usr/local/bin/win-shutdown.sh
<your-username> ALL=(ALL) NOPASSWD: /bin/systemctl start win-shutdown.service
Defaults:<your-username> !requiretty
EOF
```

Verify:
```bash
cat /etc/sudoers.d/win-shutdown
```

#### Step 4 — Bind the Key in GNOME

Exit root first, then run as your normal user:

```bash
exit

# Register custom keybinding slot
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"

# Set name
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ name "Win Shutdown"

# Set command
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command "sudo systemctl start win-shutdown.service"

# Bind to KEY_PROG2 (AI button)
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ binding "XF86Launch2"
```

Verify:
```bash
gsettings list-recursively org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/
```

Expected output:
```
org.gnome.settings-daemon.plugins.media-keys.custom-keybinding binding 'XF86Launch2'
org.gnome.settings-daemon.plugins.media-keys.custom-keybinding command 'sudo systemctl start win-shutdown.service'
org.gnome.settings-daemon.plugins.media-keys.custom-keybinding name 'Win Shutdown'
```

#### Step 5 — Final Verification

```bash
# Confirm refind.conf is clean before first real test
sudo grep -E "^timeout|^default_selection" /boot/efi/EFI/Microsoft/Boot/refind.conf
```

Expected:
```
timeout 10
default_selection "Fedora"
```

✅ Everything is ready for a first real test. **Press the special key to test the full flow.**

---

### Phase 3: Make It Self-Healing

Everything above works, but it depends on `refind.conf` staying intact between shutdowns. In practice, this file can get wiped in three different ways that have nothing to do with the shutdown flow itself:

1. **Fedora major-version upgrades** can regenerate or reset the file (observed going from Fedora 43 → 44).
2. **HP's firmware boot-repair routines** can touch the `EFI/Microsoft/Boot/` directory and clobber unrecognized files.
3. **FAT32 filesystem corruption** — the ESP is a small, non-journaled FAT32 partition being written to by two different operating systems and firmware. A write interrupted at the wrong moment (forced shutdown mid-write, power loss) can corrupt the file's allocation table entry. This has been observed directly: `chkdsk` reported `refind.conf first allocation unit is not valid. The entry will be truncated.` — the file was deleted purely by filesystem-level corruption, not by any script or upgrade process.

Because of this, treat `refind.conf` as something that **will eventually disappear or get corrupted**, and set up automatic recovery rather than only fixing it manually when you notice.

This is exactly what the [rEFInd Auto-Restore Service](#refind-auto-restore-service) below does — it already restores the rEFInd binary itself, and this repo extends it to also restore `refind.conf` from a safe backup location every boot.

---

## Full Flow Diagram

```
Normal Use (no key pressed):
  Power on → rEFInd (timeout 10, Fedora default) → choose OS → use normally ✅

Shutdown from Linux via special key:
  KEY_PROG2 pressed
       ↓
  win-shutdown.sh runs
       ↓
  refind.conf → timeout -1, default "Windows"
  Flag file created at /boot/efi/EFI/refind/shutdown_flag
       ↓
  System reboots
       ↓
  rEFInd reads config → instantly boots Windows (no menu)
       ↓
  Windows performs a COLD BOOT (Fast Startup must be off)
       ↓
  Windows starts → SYSTEM task fires at boot (before login)
       ↓
  shutdown_check.bat runs:
    Mounts EFI partition as B:
    Finds shutdown_flag
    Fixes refind.conf → verifies the fix
      Verified   → deletes flag → shutdown /s /t 5
      Not verified → keeps flag, logs error, retries next boot
    Unmounts B:
       ↓
  Clean S5 power off ✅
  Next boot: rEFInd normal, Fedora default ✅
  (If refind.conf itself is missing/corrupted, refind-protect.sh
   restores it from backup on the next Fedora boot — see below)
```

---

## rEFInd Auto-Restore Service

> ⚠️ **Critical for HP OMEN:** Windows aggressively restores its own `bootmgfw.efi` every time it boots, overwriting rEFInd. Separately, `refind.conf` can be wiped or corrupted (see [Phase 3](#phase-3-make-it-self-healing)). Without this service, rEFInd — or its config — can silently disappear, and you won't notice until a shutdown/boot cycle jumps straight to Windows with no menu.

This systemd service runs early on every Fedora boot and does two things:
1. Restores the rEFInd binary if Windows overwrote it with the real Windows Boot Manager
2. Restores `refind.conf` from a backup copy kept **off the ESP** (so the backup itself can't be wiped by the same failure modes) if the config is missing or empty

### Install the Service

```bash
sudo -i

# Save a known-good backup of refind.conf somewhere OTHER than the ESP.
# This is what the service restores from — do this once, after your config
# is confirmed working (theme loads, timeout 10, both menu entries present).
mkdir -p /etc/refind-backup
cp /boot/efi/EFI/Microsoft/Boot/refind.conf /etc/refind-backup/refind.conf

# Create the protection script
cat > /usr/local/bin/refind-protect.sh << 'EOF'
#!/bin/bash

REFIND_SOURCE="/usr/share/rEFInd/refind/refind_x64.efi"
REFIND_TARGET="/boot/efi/EFI/Microsoft/Boot/bootmgfw.efi"
CONF_BACKUP="/etc/refind-backup/refind.conf"
CONF_TARGET="/boot/efi/EFI/Microsoft/Boot/refind.conf"

# If the "bootmgfw.efi" is larger than 1MB, Windows overwrote rEFInd
FILESIZE=$(stat -c%s "$REFIND_TARGET" 2>/dev/null || echo 0)
if [ "$FILESIZE" -gt 1048576 ]; then
    cp -f "$REFIND_SOURCE" "$REFIND_TARGET"
    echo "rEFInd binary restored at $(date)" >> /var/log/refind-protect.log
else
    echo "rEFInd binary OK at $(date)" >> /var/log/refind-protect.log
fi

# If refind.conf is missing or empty, restore it from backup
CONF_SIZE=$(stat -c%s "$CONF_TARGET" 2>/dev/null || echo 0)
if [ "$CONF_SIZE" -eq 0 ]; then
    cp -f "$CONF_BACKUP" "$CONF_TARGET"
    echo "refind.conf restored at $(date)" >> /var/log/refind-protect.log
else
    echo "refind.conf OK at $(date)" >> /var/log/refind-protect.log
fi
EOF

chmod +x /usr/local/bin/refind-protect.sh

# Create the systemd service
cat > /etc/systemd/system/refind-protect.service << 'EOF'
[Unit]
Description=Restore rEFInd and its config if Windows or firmware overwrote them
DefaultDependencies=no
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/refind-protect.sh

[Install]
WantedBy=sysinit.target
EOF

# Enable and reload
systemctl enable refind-protect.service
systemctl daemon-reload
```

### Verify

```bash
systemctl is-enabled refind-protect.service
# Should show: enabled

# After next reboot, check the log
cat /var/log/refind-protect.log
# Shows lines like:
#   rEFInd binary OK at ...
#   refind.conf OK at ...
# or, if something was actually broken:
#   rEFInd binary restored at ...
#   refind.conf restored at ...
```

> Whenever you change `refind.conf` on purpose (new theme, different timeout, added an OS entry), update the backup too, or the service will "restore" it back to the old version on the next boot:
> ```bash
> sudo cp /boot/efi/EFI/Microsoft/Boot/refind.conf /etc/refind-backup/refind.conf
> ```

---

## Known Failure Modes (Read This)

These are real issues hit and fixed while building and running this setup — documented here so you don't have to rediscover them from scratch.

| Symptom | Cause | Fix |
|---|---|---|
| rEFInd menu shows but has no theme, looks broken | `refind.conf` reset to a generic default (theme `include` line lost) | Reapply `refind.conf` from [Phase 2, Step 5](#step-5--final-verification); confirm theme files still exist under `themes/rEFInd-sunset/` |
| No menu at all, instant jump to Windows, no wait | `refind.conf` is missing entirely, or `timeout`/`default_selection` are stuck from an interrupted flag-file cycle | Recreate the file; check [Troubleshooting](#troubleshooting) below |
| `Get-Content`/`Set-Content` on `refind.conf` throws `"The file or directory is corrupted and unreadable"` | Real FAT32 corruption on the ESP, not a script/config bug | Run `chkdsk B: /f /r` from Windows (or `fsck.vfat` from Linux — see below), then recreate `refind.conf` |
| Clean shutdown works most of the time but occasionally does nothing (lands back in Windows normally, no forced shutdown) | Windows **Fast Startup** is enabled, so power-on sometimes resumes from hibernation instead of a real cold boot, and the Task Scheduler `BootTrigger` never fires | `powercfg /h off` — see [Prerequisites](#prerequisites) |
| After a Fedora major-version upgrade (e.g. 43 → 44), rEFInd is themeless/broken again even though it worked before | The upgrade process regenerated or truncated `refind.conf`; theme files and the rEFInd binary itself are typically untouched | Confirm theme + binary are intact, then just reapply `refind.conf`; install the [Auto-Restore Service](#refind-auto-restore-service) so this self-heals on every future upgrade |

### Checking the ESP filesystem for corruption

If you ever see unreadable-file errors touching `refind.conf` (or anything else on the ESP), check the filesystem itself before assuming it's a script bug.

**From Windows:**
```powershell
mountvol B: /S
chkdsk B: /f /r
```
`/r` locates bad sectors and recovers readable data — slower but more thorough. If it reports something like `first allocation unit is not valid. The entry will be truncated`, that confirms real corruption, and the affected file will now read as empty or missing.

**From Linux:**
```bash
sudo umount /boot/efi
sudo fsck.vfat -v /dev/nvme0n1p3   # replace with your actual ESP device
sudo mount /boot/efi
```
A clean run reports a file/cluster summary with no errors. If it flags cross-linked files or bad chains, note which files are affected — it may not be limited to `refind.conf`.

---

## Hide GRUB Menu (Optional)

By default, selecting Fedora from rEFInd shows the GRUB menu before booting. To skip it:

```bash
sudo nano /etc/default/grub
# Change: GRUB_TIMEOUT=5
# To:     GRUB_TIMEOUT=0

sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

After reboot, rEFInd → Fedora boots directly with no GRUB menu in between.

---

## Troubleshooting

### rEFInd menu disappeared after pressing key
The flag file wasn't processed — `refind.conf` is stuck with `timeout -1`. Fix from Linux:

```bash
sudo sed -i 's/^timeout .*/timeout 10/' /boot/efi/EFI/Microsoft/Boot/refind.conf
sudo sed -i 's/^default_selection .*/default_selection "Fedora"/' /boot/efi/EFI/Microsoft/Boot/refind.conf
```

If this keeps happening rather than being a one-off, check whether Fast Startup is enabled on Windows (see [Prerequisites](#prerequisites)) — that's the most common repeat cause.

### rEFInd menu appears but jumps straight to Windows / doesn't wait
Same root cause as above — check `timeout` and `default_selection` values:
```bash
sudo grep -E "^timeout|^default_selection" /boot/efi/EFI/Microsoft/Boot/refind.conf
```
If the file itself doesn't exist at all, see the next section.

### `refind.conf` is missing entirely (not just reset)
Recreate it fully — see [Phase 2, Step 5](#step-5--final-verification) for the expected values, or reuse your backup:
```bash
sudo cp /etc/refind-backup/refind.conf /boot/efi/EFI/Microsoft/Boot/refind.conf
```
If you don't have the [Auto-Restore Service](#refind-auto-restore-service) installed yet, install it now so this stops requiring manual intervention.

If you don't have a backup and the ESP has no obvious corruption, rebuild it from scratch using the config block in [Phase 2, Step 5](#step-5--final-verification), then immediately save a backup copy per [Phase 3](#phase-3-make-it-self-healing).

### Windows auto-shuts down on normal boot
A stale flag file exists. Remove it from Linux:

```bash
sudo rm -f /boot/efi/EFI/refind/shutdown_flag
```

Also restore `refind.conf`:
```bash
sudo sed -i 's/^timeout .*/timeout 10/' /boot/efi/EFI/Microsoft/Boot/refind.conf
sudo sed -i 's/^default_selection .*/default_selection "Fedora"/' /boot/efi/EFI/Microsoft/Boot/refind.conf
```

### Clean shutdown works inconsistently ("sometimes" fails)
This is almost always one of two things, in order of likelihood:
1. **Fast Startup is enabled on Windows** — see [Prerequisites](#prerequisites). This is the single most common cause.
2. **The batch script silently failed** on a previous run (mount failure, missing config, etc.) and consumed the flag without actually fixing anything, if you're using an older non-hardened version of `shutdown_check.bat`. Update to the version in [Phase 1, Step 1](#step-1--create-the-batch-script), which never deletes the flag until the fix is verified, and check `C:\shutdown_check.log` after a failed run to see exactly which check failed.

### Can't boot Windows to fix Task Scheduler (auto-shutdown loop)
Delete the task directly from Linux:

```bash
sudo mkdir -p /mnt/windows
sudo mount /dev/nvme0n1p2 /mnt/windows
sudo rm -f "/mnt/windows/Windows/System32/Tasks/Linux Shutdown Task"
sudo umount /mnt/windows
```

### Key press does nothing
The `sudo` in the GNOME keybinding may be failing silently. Verify the systemd service runs manually:

```bash
sudo systemctl start win-shutdown.service
journalctl -u win-shutdown.service -n 20
```

### Find your Windows partition
```bash
lsblk -o NAME,FSTYPE,LABEL,SIZE
```
Look for `ntfs` partition — usually `nvme0n1p2` for system, `nvme0n1p3` for data.

---

## Reverting Everything

To completely remove all changes:

```bash
# Linux side
sudo rm -f /usr/local/bin/win-shutdown.sh
sudo rm -f /etc/sudoers.d/win-shutdown
sudo systemctl stop win-shutdown.service 2>/dev/null
sudo rm -f /etc/systemd/system/win-shutdown.service

# Remove rEFInd protect service
sudo systemctl disable refind-protect.service 2>/dev/null
sudo rm -f /usr/local/bin/refind-protect.sh
sudo rm -f /etc/systemd/system/refind-protect.service
sudo rm -rf /etc/refind-backup

sudo systemctl daemon-reload

# Remove GNOME key binding
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "[]"

# Restore refind.conf
sudo sed -i 's/^timeout .*/timeout 10/' /boot/efi/EFI/Microsoft/Boot/refind.conf
sudo sed -i 's/^default_selection .*/default_selection "Fedora"/' /boot/efi/EFI/Microsoft/Boot/refind.conf

# Remove flag file if exists
sudo rm -f /boot/efi/EFI/refind/shutdown_flag
```

On Windows side:
1. Open `taskschd.msc`
2. Find and delete **"Linux Shutdown Task"**
3. Delete `C:\shutdown_check.bat` and `C:\shutdown_check.log`
4. Optionally re-enable Fast Startup / Hibernate if you disabled them only for this setup:
   ```powershell
   powercfg /h on
   ```

---

## Why efibootmgr Doesn't Work

You might think the simpler solution is `efibootmgr --bootnext` to boot Windows directly. This **does not work** on HP OMEN and many gaming laptops because:

- HP firmware **deletes unknown EFI boot entries** on every boot
- The `BootNext` EFI variable is **ignored or cleared** by HP's firmware
- This is a known issue with HP, Lenovo, and ASUS gaming series laptops
- The firmware enforces its own boot order and doesn't respect OS-level EFI variable writes reliably

The `refind.conf` + flag file approach works because it operates entirely at the **filesystem level** (FAT32 EFI partition) which the firmware cannot interfere with. The trade-off is that this filesystem-level approach inherits FAT32's own reliability limits — see [Known Failure Modes](#known-failure-modes-read-this).

---

## Hardware Info

| Item | Detail |
|------|--------|
| Device | HP OMEN 16 |
| Boot Manager | rEFInd |
| Linux | Fedora (any distro applies) |
| Special Key | AI Button (`KEY_PROG2`, keycode 149, X11: `XF86Launch2`) |
| EFI Partition | `/dev/nvme0n1p4` mounted at `/boot/efi` (verify your own with `findmnt /boot/efi`) |
| rEFInd Config | `/boot/efi/EFI/Microsoft/Boot/refind.conf` |
| Config Backup | `/etc/refind-backup/refind.conf` (off-ESP, used for auto-restore) |
| Flag File | `/boot/efi/EFI/refind/shutdown_flag` |
| Windows Script | `C:\shutdown_check.bat` |
| Windows Log | `C:\shutdown_check.log` |
| Windows Task | `Linux Shutdown Task` (Task Scheduler, runs as SYSTEM, `At startup` trigger) |
| Required Windows Setting | Fast Startup **disabled** (`powercfg /h off`) |

---

## Related Documentation

- [rEFInd Setup & Customization on HP OMEN 16](https://github.com/iammhador/hp-omen-refind-setup) — base rEFInd install, theme, and config reference this fix builds on top of
- [rEFInd Official Docs](https://www.rodsbooks.com/refind/)
- [rEFInd-sunset Theme](https://github.com/AshleyTharp/rEFInd-sunset)

---

## Credits

Solution developed through a debugging session identifying HP OMEN firmware-level EFI restrictions and ACPI S5 shutdown issues, and refined through weeks of real-world testing that surfaced and fixed Windows Fast Startup interference, FAT32-level corruption on the EFI System Partition, and race conditions in the original shutdown-check script.
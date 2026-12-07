# 🕵️‍♂️ WHITEHATS INDIA DISCORD PROTECTOR (v3.0 Cyber Edition)

A Windows desktop tool from **WhiteHats India** for protecting Discord session files and reviewing who may have access to browser data.

---

## 🚀 Executables

1. **`WhiteHatsIndiaDiscordProtector.exe`** (Recommended)
   - **Self-contained, portable single-file executable** for Windows x64.
   - Features the official **WhiteHats India** icon & branding embedded directly into the application.
   - Runs on any Windows 10/11 x64 PC with zero dependencies.
2. **`WhiteHatsIndiaDiscordProtector-Light.exe`**
   - Lightweight version for systems with the x64 .NET 9 Desktop Runtime installed.

---

## 🎨 Unique & Professional Cyber Security UI

- **Obsidian Black Theme**: Deep cyber palette (`#0B0D11`) with Neon Emerald Green (`#00E676`) and Cyber Sky Cyan (`#38BDF8`) accents.
- **Embedded WhiteHats Logo**: The official WhiteHats detective icon is rendered directly in the header, window title bar, and system tray.
- **Real-Time HUD Stat Cards**:
  - Number of Discord file locks held, decoy monitoring setting, response to decoy alerts, and dashboard capture status.
- **Privacy tools** show local browser encryption policy settings and folder access grants without opening credential files.
- **Windows Auto-Start** launches the protector at sign-in. Offline locks last for the current run.

---

## ⚙️ How the Defense Mechanism Works

1. **Discord Master Key Kernel Exclusive Lock (`FileShare.None`)**:
   - Holds an exclusive unshared lock on the `Local State` file of Discord desktop clients.
   - While the lock is held, Windows rejects new attempts to open that file. The dashboard shows which locks are held.
2. **Discord Dynamic Launch Handshake**:
   - The protector releases the lock during Discord startup and attempts to acquire it again after initialization.
3. **Browser decoys**
   - Web browsers (Google Chrome, Edge, Brave) require instant boot access to `Local State` to maintain persistent Google account sync without pausing or logging out.
   - The protector watches decoys in supported profile directories for creation and writes. A read alone does not trigger a notification.
   - When a decoy changes, Windows Restart Manager can identify processes still holding the file. The default response is an alert for a matching process in a temporary or downloads directory. Termination is optional.
4. **Cold Vault Mode**:
   - Encrypts offline session files with AES-256-GCM + DPAPI for ultra-secure cold storage.

---

## 🖥️ Quick Start Guide

1. Double-click **`WhiteHatsIndiaDiscordProtector.exe`**.
2. The Shield **arms automatically** on startup.
3. Open **Privacy tools** to review local settings. **Check again** refreshes the report. You can also run `.\WhiteHatsIndiaDiscordProtector.exe --verify | Out-Host` in PowerShell for the same read-only check. The existing `--test` and `-t` commands open this report too.
4. With **Minimize to Tray on Close** enabled, closing the dashboard keeps the protector running in the Windows system tray.

### If a Discord token was exposed

Disconnect the affected PC. From a trusted device, change your Discord password, review signed-in devices, remove unfamiliar authorized apps, and enable MFA. Save your work and run Microsoft Defender Offline before signing in on the affected PC again. Local file locks cannot revoke an existing session or clean an infected PC. [Discord account recovery](https://support.discord.com/hc/en-us/articles/24160905919511-My-Discord-Account-was-Hacked-or-Compromised) · [Microsoft Defender Offline](https://support.microsoft.com/en-au/defender/troubleshoot-problems-with-detecting-and-removing-malware)

### Using Privacy tools

- **Lock closed Discord sessions** requires all supported Discord desktop clients to be closed. It holds exclusive Windows handles on the existing session key file and LevelDB tables and journals for Standard, Canary, PTB, Development, and Lightcord profiles. If a required file is busy, the attempt releases its handles and reports the failure. Select **Unlock** before starting Discord. Pausing or exiting the protector also releases the locks. Browser sessions, existing copies, process memory, and files created later are outside this lock's scope.
- **Discord desktop file use** shows processes Windows Restart Manager found holding a monitored file at the latest check. While armed, the protector samples approximately every five seconds and logs new observations under **FILE USE**. Legitimate clients can appear in the list. Brief reads can fall between samples. Use **Check again** to display the latest snapshot.
- **Browser encryption** shows the computer and user registry settings for app-bound encryption in Chrome, Edge, and Brave. An unset value leaves the browser default in effect. Actual encryption depends on the browser and installation. Check the browser's own policy page if a value is disabled or unexpected.
- **Folder permissions** flags read grants for broad groups such as Everyone, and for other local, domain, or Microsoft Entra accounts and groups on known profile roots and the Windows user key folder. Review a flagged folder under **Properties → Security → Advanced**. Effective access also depends on deny rules, group membership, and permissions on individual files.
- **Block a program** creates an outbound Windows Firewall rule for the exact executable you choose, across all network profiles and Windows users. It requires Windows administrator approval and affects all destinations, including webhooks. To undo it, choose **Remove a block** and enter the original executable path, even if the file was deleted. Rules are also visible under **Outbound Rules** in Windows Firewall with Advanced Security, with names starting with `WhiteHats outbound block`.
- **Dashboard capture** shows whether Windows accepted the request to exclude the protector dashboard from supported screenshots and recordings. The privacy report window also requests exclusion. Other apps and capture methods are outside its coverage.

### Verify the offline lock with disposable files

Run `.\WhiteHatsIndiaDiscordProtector.exe --test-offline-lock | Out-Host` in PowerShell. It creates a temporary fixture, verifies that Windows refuses a second read handle while locked, releases the handles, and checks that the original contents are readable again. The test exits with code 0 on success.

### Optional browser encryption policy

From an administrator PowerShell window on a trusted PC, run `.\WhiteHatsIndiaDiscordProtector.exe --apply-browser-encryption | Out-Host` to set the machine's `ApplicationBoundEncryptionEnabled` DWORD to 1 for Chrome, Edge, and Brave. This affects all users and can replace an explicitly disabled local setting. On a managed PC, coordinate with the policy administrator. Close and reopen the browsers and verify their effective settings on their policy pages.

Run `.\WhiteHatsIndiaDiscordProtector.exe --revert-browser-encryption | Out-Host` to restore saved values, including previously absent values. Settings already enabled before applying are left in place. The tool preserves subsequent edits that differ from its enabled value. The policy applies to supported browser data. Discord desktop manages its own session storage. [Chrome policy documentation](https://support.google.com/chrome/a/answer/2657289) · [Edge policy documentation](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies/ApplicationBoundEncryptionEnabled)

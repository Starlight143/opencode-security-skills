---
name: workstation-hardening-checklist
description: Harden a Windows workstation after a scare or compromise by reducing exposure, trimming risky software, and validating the remaining attack surface.
---

# Workstation Hardening Checklist

Use this skill when a Windows machine needs post-incident hardening, exposure reduction, or a practical security cleanup without jumping straight to a reinstall.

## Goals

- Reduce remote exposure and unnecessary services.
- Remove or downgrade risky software surfaces.
- Improve browser, script, and account hygiene.
- End with a short prioritized hardening plan.

## Principles

- Prefer reversible hardening first: disable or set to manual before deleting.
- Validate with evidence after every change.
- Distinguish true security reduction from cosmetic cleanup.
- Focus on exposure, privilege, persistence, and user-space risk.

## Baseline Checks

- Defender status, tamper protection, recent detections.
- Firewall profile state and exposed inbound rules.
- Update posture and BitLocker status.
- UAC, SmartScreen, execution policy, script-host settings.

## Exposure Reduction

### Remote Management

- Check and disable as needed: RDP, Remote Assistance, WinRM, RemoteRegistry.
- Review remote-control tools: Chrome Remote Desktop, AnyDesk, RustDesk, TeamViewer, Webex, ScreenConnect, Sunlogin, ToDesk.
- If a tool is still needed, set it to manual start and document why.

### Network Services

- Inspect listening ports and map them to services.
- Review SMB exposure on `139/445` and verify whether `LanmanServer` is truly needed.
- If VMware is installed, reduce `vmware-authd` exposure when remote features are unused.
- Prefer closing exposure through service changes and firewall rules, then re-verify ports.

## Risky Software Surfaces

- Remove or isolate cracks, keygens, patchers, loaders, unknown APKs, and other PUA-class artifacts.
- Review VPNs, download managers, packet filters, and browser traffic interceptors.
- Check PATH for user-writable directories, especially current directory `.` and ad-hoc tool bins.
- Review scheduled tasks, startup items, autoruns, and services with binaries from AppData, Temp, Downloads, or Desktop.

## Browser Hardening

- Treat old Default profiles as suspect after a security event.
- Create a new clean profile for sensitive work.
- Remove broad-privilege extensions unless there is a clear business need.
- Flag `<all_urls>`, `webRequest`, `webRequestBlocking`, `debugger`, side-loading, and developer mode.
- Verify sync and account state; avoid repopulating a cleaned profile with old sync state.

## Sensitive Material Audit

- Check for local SSH keys, cloud credentials, `.env` files, wallet seeds, API keys, and token files.
- Decide whether any keys should be rotated based on the incident scope.
- Review PowerShell history for tunnels, remote commands, and suspicious one-liners.

## Verification Steps

- Re-check listening ports after service changes.
- Re-check relevant services after reboot if exposure appears to persist.
- Confirm removed software is gone from both program files and user profile remnants.
- Confirm Defender exclusions were removed if any had been present.

## Final Output

Always report:

- What was hardened
- What still remains exposed
- What still requires manual follow-up
- Which risks are acceptable versus unnecessary

## Good Outcome Example

- "RDP is off, RemoteRegistry is disabled, SMB exposure is reduced pending reboot verification, and old browser profiles are retired from sensitive use."

## Bad Outcome Example

- "I cleaned some things up" without stating what changed or what remains.

---
name: wallet-breach-triage
description: Investigate a suspected Windows browser or wallet compromise, separate active compromise from historical exposure, and produce evidence-based containment steps.
---

# Wallet Breach Triage

Use this skill when a user suspects a wallet theft, browser compromise, extension abuse, seed exposure, remote control, or broader desktop security issue on Windows.

## Goals

- Determine whether the incident looks like seed/private-key exposure, malicious signing, browser injection, remote control, or active malware.
- Separate active compromise from historical exposure and weak security hygiene.
- Identify the highest-value containment steps without guessing.
- Preserve user trust by explaining what is proven, what is likely, and what remains unproven.

## Core Rules

- Do not speculate about malware that was not observed.
- Do not equate a clean scan with a clean machine.
- Do not equate a suspicious artifact with confirmed compromise unless a direct chain exists.
- Prefer local evidence over generic advice.
- Keep the final assessment explicit: active compromise, historical exposure, or unresolved but unproven.

## Investigation Flow

### 1. Establish the Incident Shape

- Ask or infer what was stolen: native coin transfer, token drain, allowance abuse, wallet session abuse, or account takeover.
- If chain data is available, classify the theft pattern first.
- Treat direct native-coin transfers as wallet-control risk, not simple allowance abuse.

### 2. Check Security Baseline

- Inspect Defender status: real-time protection, behavior monitoring, tamper protection, signature freshness, scan age.
- Review recent Defender detections and operational events.
- Check firewall status and note whether inbound rules are broadly exposed.
- Note BitLocker, update posture, and obvious security downgrades.

### 3. Hunt for Active Malware or Remote Control

- Review startup items, autorun registry entries, scheduled tasks, and non-Microsoft services.
- Enumerate running processes, especially anything launched from user-writable locations such as AppData, Downloads, Temp, or Desktop.
- Review established outbound connections and listening ports.
- Look specifically for remote-control tools, tunnels, or browser automation helpers.
- Check if suspicious services or listeners survive reboot or manual disable attempts.

### 4. Audit Browser Trust Surfaces

- Inspect Chrome and Edge profiles, not just one browser.
- Read Local State, Preferences, and Secure Preferences.
- Enumerate installed extensions, their source, install location, update source, and broad permissions.
- Flag side-loaded extensions, developer mode, `<all_urls>`, `webRequest`, `debugger`, or extension remnants with missing files.
- Check browser policies and forced-install locations in HKCU and HKLM.
- Treat old Default profiles as untrusted if they contain side-load history or high-privilege extension sprawl.

### 5. Reconstruct the Exposure Timeline

- Query browser history around the suspected compromise window.
- Identify whether wallet recovery or import happened in an official extension page or an external site.
- Correlate browser history with remote-desktop usage, suspicious downloads, extension changes, and Defender detections.
- Use extension storage and filesystem timestamps to locate install or update windows.
- Be explicit when evidence was overwritten by reinstall, clearing, or browser reset.

### 6. Check Deeper Persistence and Execution Hijack Surfaces

- Review WMI event subscriptions.
- Check AMSI provider registrations.
- Check AppInit_DLLs, IFEO, SilentProcessExit, ShellExecuteHooks, and shell extension approvals.
- Look for drivers and services loaded from user-space or unusual paths.
- Check for dump artifacts, especially lsass dumps, crash dumps, and suspicious temp output.
- Review PowerShell history, SSH tunnel history, and remote connection history.

### 7. Check General Security Hygiene Risks

- Review risky downloads such as cracks, patchers, APKs, loaders, or password-recovery tools.
- Note VPNs, download managers, packet filters, and browser-level traffic interceptors.
- Review PATH entries for user-writable directories and current-directory execution risk.
- Check local admin posture, execution policy, UAC status, and script-host settings.
- Check whether SMB, RDP, WinRM, or other remote-management surfaces are enabled beyond need.

## Interpretation Guide

### Strong Evidence of Active Compromise

- Unknown process from AppData, Temp, Downloads, or another user-writable path with active network behavior.
- Malicious or unexplained WMI consumer, IFEO debugger, AMSI tampering, or dump artifacts.
- Active remote-control software the user cannot explain.
- Browser extension that is present, enabled, broad-privilege, and not legitimately installed.

### Strong Evidence of Historical Exposure

- Side-loaded browser extension remnants.
- Removed but previously installed remote desktop software.
- Browser profile showing high-privilege extension sprawl and prior unsafe configuration.
- Defender detections on hack tools, PUA payloads, or risky archives.
- Official wallet import page used on a browser profile that was not trustworthy.

### Weak Evidence That Should Not Be Overstated

- Generic system lag without resource anomalies.
- Normal crash dumps from common applications.
- Built-in browser extensions or OS shell entries without suspicious paths.
- Generic Defender warning text before results are reviewed.

## Containment Priorities

1. Treat the compromised wallet or seed as burned.
2. Move value to a new wallet created in a trusted environment.
3. Revoke approvals and sessions where relevant.
4. Retire old browser profiles used during the event.
5. Remove unneeded broad-privilege extensions and remote-access software.
6. Reset high-value sessions and passwords if browser session theft is plausible.
7. Close unnecessary listening services or remote-management features.
8. Preserve a clear written conclusion for the user.

## Required Final Output

Always end with these sections, even if brief:

- What is proven
- What is most likely
- What is not proven
- Remaining risks
- Immediate next steps

## Good Final Framing

- "I found no hard evidence of active malware, but I did find historical exposure conditions that are sufficient to explain a wallet compromise."
- "This looks more like wallet-control exposure than allowance abuse."
- "The browser profile is not trustworthy even though the current scans are mostly clean."

## Bad Final Framing

- "Everything is safe now."
- "It must have been this exact malware" when no direct evidence exists.
- "No virus found, so nothing happened."

## Suggested Tool Order

- Defender status and detections
- Startup items, scheduled tasks, services, autoruns
- Processes, listening ports, established connections
- Browser profiles, policies, extensions, history
- WMI, registry execution-hijack surfaces, dump artifacts
- Remote-management services and security posture
- Final synthesis with confidence level

## Confidence Levels

- High confidence: observed process, observed registry hijack, observed extension, observed dump, observed active connection.
- Medium confidence: historical remnants, removed software, timeline correlation, prior unsafe profile state.
- Low confidence: generic slowness, uncorrelated warnings, ambiguous logs.

Use this skill to produce an incident narrative that is technically grounded, careful with uncertainty, and immediately useful to the user.

---
name: browser-profile-reset
description: Safely retire an untrusted Chrome or Edge profile, preserve necessary data, and rebuild a clean profile for sensitive browsing.
---

# Browser Profile Reset

Use this skill when a browser profile has become high risk because of extension sprawl, side-loading, suspicious settings, unwanted redirects, or post-compromise distrust.

## Goals

- Separate trusted browsing from an untrusted old profile.
- Preserve only the minimum data worth carrying forward.
- Rebuild a clean browser profile with low attack surface.

## Do Not Assume

- Do not assume extension removal fully cleans a profile.
- Do not assume sync state is clean.
- Do not reuse a profile for wallet or high-value account activity after a compromise scare.

## Triage Checklist

- Identify active profiles through `Local State`.
- Inspect `Preferences` and `Secure Preferences` for:
  - developer mode
  - side-loaded extension metadata
  - startup URL hijacks
  - force-install policy remnants
  - extension state entries with missing files
- Enumerate installed extensions with source, location, permissions, and filesystem presence.

## Data to Preserve Carefully

- Bookmarks, if needed.
- A short allowlist of truly necessary extensions.
- Nothing else by default.

## Data to Avoid Carrying Forward Automatically

- Old cookies and sessions.
- Stored passwords unless separately reviewed.
- Sync-restored settings from the old profile.
- Extension local storage from the untrusted profile.

## Reset Strategy

1. Create a new browser profile.
2. Do not sign in or enable sync until the profile is known-good.
3. Install only the minimum required extensions.
4. Verify every extension's permissions and store origin.
5. Use the new profile for all sensitive work.
6. Keep the old profile only for forensic reference or retire it fully.

## Wallet-Specific Rules

- Never input a recovery phrase into an untrusted old profile.
- Do not import an old wallet seed into a post-incident browser profile.
- Prefer hardware wallets for signing and keep hot-wallet balances intentionally small.

## Validation

- Confirm no side-loaded extension paths remain active.
- Confirm sync is off or intentionally re-enabled after review.
- Confirm broad-permission extensions are either absent or justified.

## Final Output

Always state:

- Whether the old profile remains untrusted
- What was safely preserved
- What was intentionally discarded
- Which profile should be used for future sensitive work

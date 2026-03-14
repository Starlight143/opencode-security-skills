---
name: wallet-safe-ops
description: Guide safe day-to-day wallet operations on a desktop using strict environment separation, hardware wallets, and low-trust hot-wallet practices.
---

# Wallet Safe Ops

Use this skill when a user wants operational guidance for safer wallet use after a scare, compromise, or general risk review.

## Goals

- Keep high-value assets away from hot-wallet risk.
- Reduce browser and workstation trust assumptions.
- Create repeatable rules for daily wallet activity.

## Core Model

- Cold wallet for meaningful value.
- Daily hot wallet for limited working funds.
- Trash wallet for unknown dApps, airdrops, and experiments.

## Non-Negotiables

- Never reuse a burned seed.
- Never type a hardware-wallet seed into a computer or phone.
- Never treat incognito mode as a security boundary.
- Never trust a wallet transaction without checking the signing device screen.

## Environment Rules

- Use a dedicated browser profile for wallet activity.
- Keep the wallet profile near-zero-extension.
- Avoid translator, downloader, VPN, script, coupon, shopping, and generic privacy extensions in the wallet profile.
- Keep wallet activity separate from the user’s messy daily profile.

## Hardware Wallet Rules

- Create and store the seed on the hardware wallet only.
- Verify address, chain, and amount on the device screen.
- Avoid blind signing unless the action is understood and unavoidable.
- Keep firmware and companion software official and current.

## Hot Wallet Rules

- Fund it with only disposable amounts.
- Assume it may eventually be lost.
- Use separate hot wallets for daily use and risky experimentation.
- Revoke approvals regularly.

## Incident Rules

- If a hot wallet is drained, treat the seed as permanently burned.
- Move surviving value to a new wallet created in a trusted environment.
- Retire the browser profile used during the event.
- Check sessions, approvals, and sensitive browser state after the incident.

## Operational Checklist Before Sensitive Use

- Confirm the browser profile is the clean wallet profile.
- Confirm only expected extensions are installed.
- Confirm no seed entry is required.
- Confirm the device screen matches the transaction.
- Confirm the amount at risk is acceptable.

## Final Output

Always give the user:

- The safe environment setup
- The wallet separation plan
- The signing rules
- The post-incident fallback plan

## Good Final Framing

- "Use the hardware wallet as the trust anchor and the browser as a disposable interface."

## Bad Final Framing

- "A hardware wallet means the computer no longer matters."

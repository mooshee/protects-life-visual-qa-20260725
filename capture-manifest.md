# Protects Life final B1/B2 capture manifest

- Date: 2026-07-25
- Desktop viewport: 1440 × 960 CSS pixels
- Mobile viewport: 390 × 844 CSS pixels
- Screenshots: 20
- Data: isolated synthetic fixture
- Product policy was not changed.

| Route | State | Viewport | Filename | Console / network notes |
|---|---|---:|---|---|
| `/sign-in` | default | desktop | `sign-in-default-desktop.png` | None |
| `/sign-in` | validation error | desktop | `sign-in-validation-error-desktop.png` | Invalid or expired link error visible |
| `/dashboard` | default | desktop | `dashboard-default-desktop.png` | 302 auth verify; 200 session refresh |
| `/agent` | header, applications, partners, referrals | desktop | `agent-header-applications-partners-referrals-desktop.png` | Seeded rows; no empty row appeared |
| `/agent/licensing` | evidence and TN, MO, WA, WI warnings | desktop | `agent-licensing-evidence-warnings-desktop.png` | None |
| `/agent/licensing` | states table default | desktop | `agent-licensing-states-default-desktop.png` | 14 enabled; WI off |
| `/agent/licensing` | toggle on with attestation | desktop | `agent-licensing-toggle-on-desktop.png` | 200 save |
| `/agent/licensing` | refresh persistence | desktop | `agent-licensing-refresh-persistence-desktop.png` | WI remained on |
| `/agent/licensing` | toggle off | desktop | `agent-licensing-toggle-off-desktop.png` | 200 save |
| `/agent/licensing` | fresh-auth interstitial | desktop | `agent-licensing-fresh-auth-interstitial-desktop.png` | Expected 401 state request; 200 auth request; WI stayed off |
| `/sign-in` | default | mobile | `sign-in-default-mobile.png` | None |
| `/sign-in` | validation error | mobile | `sign-in-validation-error-mobile.png` | Invalid or expired link error visible |
| `/dashboard` | default | mobile | `dashboard-default-mobile.png` | 302 auth verify; 200 session refresh |
| `/agent` | header, applications, partners, referrals | mobile | `agent-header-applications-partners-referrals-mobile.png` | Seeded rows; no empty row appeared |
| `/agent/licensing` | evidence and TN, MO, WA, WI warnings | mobile | `agent-licensing-evidence-warnings-mobile.png` | None |
| `/agent/licensing` | states table default | mobile | `agent-licensing-states-default-mobile.png` | 14 enabled; WI off |
| `/agent/licensing` | toggle on with attestation | mobile | `agent-licensing-toggle-on-mobile.png` | 200 save |
| `/agent/licensing` | refresh persistence | mobile | `agent-licensing-refresh-persistence-mobile.png` | WI remained on |
| `/agent/licensing` | toggle off | mobile | `agent-licensing-toggle-off-mobile.png` | 200 save |
| `/agent/licensing` | fresh-auth interstitial | mobile | `agent-licensing-fresh-auth-interstitial-mobile.png` | Expected 401 state request; 200 auth request; WI stayed off |

Measured layout evidence:

- Whole-page horizontal overflow: 0px.
- Dashboard payout status-to-button gap: 24px.
- Licensing table-wrapper overflow: 0px.
- Mobile licensing warning/status-to-toggle minimum gap: 25px.
- Licensing toggle-label minimum hit height: 44px.

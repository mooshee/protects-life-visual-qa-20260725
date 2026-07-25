# Protects Life P2 re-audit capture manifest

- Date: 2026-07-25
- Canonical PR: https://github.com/mooshee/protects-life/pull/6
- Canonical pack:
  `docs/engineering/e2e-captures/2026-07-25-agent-licensing-reaudit-2/`
- UI commit: `5711ff1dc33811f13a695be8b271753880f7bbeb`
- Desktop viewport: 1440 × 960 CSS pixels
- Mobile viewport: 390 × 844 CSS pixels
- Screenshots: 14
- Data: isolated synthetic fixture
- Product policy was not changed.

| Route | State | Viewport | Filename | Console / network notes |
|---|---|---:|---|---|
| `/agent` | header, applications, partners, referrals | desktop | `agent-header-applications-partners-referrals-desktop.png` | 302 auth verify; 200 session refresh; 0px overflow; nine semantic email break points |
| `/agent/licensing` | evidence and TN, MO, WA, WI warnings | desktop | `agent-licensing-evidence-warnings-desktop.png` | All warnings visible; 0px overflow; 44px toggle target |
| `/agent/licensing` | states table default | desktop | `agent-licensing-states-default-desktop.png` | 14 enabled; WI off; 0px overflow |
| `/agent/licensing` | toggle on with attestation | desktop | `agent-licensing-toggle-on-desktop.png` | 200 save |
| `/agent/licensing` | refresh persistence | desktop | `agent-licensing-refresh-persistence-desktop.png` | WI remained on |
| `/agent/licensing` | toggle off | desktop | `agent-licensing-toggle-off-desktop.png` | 200 save |
| `/agent/licensing` | fresh-auth interstitial | desktop | `agent-licensing-fresh-auth-interstitial-desktop.png` | Expected 401 state request; 200 auth request; WI stayed off |
| `/agent` | header, applications, partners, referrals | mobile | `agent-header-applications-partners-referrals-mobile.png` | 302 auth verify; 200 session refresh; 0px overflow; nine semantic email break points |
| `/agent/licensing` | evidence and TN, MO, WA, WI warnings | mobile | `agent-licensing-evidence-warnings-mobile.png` | Real warnings visible; clean cards omit the empty-warning row; 27px text-to-toggle gap |
| `/agent/licensing` | states table default | mobile | `agent-licensing-states-default-mobile.png` | 14 enabled; WI off; 0px overflow; 27px text-to-toggle gap |
| `/agent/licensing` | toggle on with attestation | mobile | `agent-licensing-toggle-on-mobile.png` | 200 save |
| `/agent/licensing` | refresh persistence | mobile | `agent-licensing-refresh-persistence-mobile.png` | WI remained on |
| `/agent/licensing` | toggle off | mobile | `agent-licensing-toggle-off-mobile.png` | 200 save |
| `/agent/licensing` | fresh-auth interstitial | mobile | `agent-licensing-fresh-auth-interstitial-mobile.png` | Expected 401 state request; 200 auth request; WI stayed off |

Measured layout evidence:

- Whole-page horizontal overflow: 0px.
- Agent table-wrapper overflow: 0px.
- Long agent emails use semantic break points and remain contained.
- Licensing table-wrapper overflow: 0px.
- Clean licensing cards omit the visible empty-warning row.
- Mobile licensing warning/status-to-toggle minimum gap: 27px.
- Licensing toggle-label minimum hit height: 44px.

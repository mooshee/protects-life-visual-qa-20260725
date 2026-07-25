# Web Grok audit prompt

Audit every desktop/mobile screenshot at:

https://mooshee.github.io/protects-life-visual-qa-20260725/

If GitHub Pages is still deploying, use the public repository and its `images`
folder directly:

https://github.com/mooshee/protects-life-visual-qa-20260725

https://github.com/mooshee/protects-life-visual-qa-20260725/tree/main/images

Use the linked capture manifest for route, state, viewport, and expected network
notes. Inspect all 14 original PNGs before giving an overall verdict.

Check:

- visual clarity, wrapping, contrast, spacing, containment, and readable state
  identity;
- no page or inner horizontal overflow;
- at least 24px from explanatory or status text to the first action;
- preferably at least 44px touch targets;
- licensing warnings and controls remain readable on 390px mobile;
- long agent emails wrap at useful separators without mid-word splits;
- clean licensing cards avoid a visible empty-warning row and excess density;
- WI toggle on, refresh persistence, toggle off, and fresh-auth states remain
  distinct;
- TN CE, MO, WA, and WI warning evidence remains visible;
- the expected fresh-auth 401 state request followed by the 200 auth request is
  behavior evidence, not a visual error.

Return:

1. Overall PASS or FAIL. Pass only with P0: 0, P1: 0, P2: 0.
2. Unique P0, P1, and P2 findings without duplicate roots.
3. A 10-pair desktop/mobile coverage table.
4. Accepted, rejected, and unresolved items.
5. Evidence limits.

Do not propose or infer a product-policy change. Soft delivery remains in
effect.

# FinTrack architecture & design

## Product architecture

FinTrack is a React/Express/tRPC/Drizzle Webdev application. Manus OAuth supplies secure account access and the existing `webdev_app_session` session contract. The first release keeps the dashboard interaction model client-side with seeded INR sample data so the college-project workflow is immediately demonstrable; the managed MySQL schema remains available for future transaction and budget persistence.

Primary source areas:
- `client/src/pages/Home.tsx`: authenticated shell, navigation, dashboard views, and finance interactions.
- `client/src/const.ts` and `client/src/_core/hooks/useAuth.ts`: secure login/logout flow.
- `server/_core/*`: platform auth/session implementation from the managed starter.
- `public/manus-routes.json`: route manifest for `/` and `/404`.

## Design direction

### Considered styles
1. **Ledger Modernism** — a quiet navy interface with mint signals and editorial finance typography. (0.62)
2. **Warm Paper Planner** — cream surfaces, terracotta accents, and notebook-like budget summaries. (0.18)
3. **Midnight Terminal** — dark graphite, electric lime, and dense data-console interactions. (0.20)

### Chosen movement: Ledger Modernism

FinTrack should feel like a trustworthy financial instrument: calm enough for daily use, structured enough for a final-year project demo, and more distinctive than a generic SaaS dashboard.

### Core principles
- **Clarity over density:** important money movement is readable at a glance.
- **Signals, not alarms:** mint and amber communicate progress and attention without anxiety.
- **Visible provenance:** category labels, dates, and account context make each number explainable.
- **Actionable analysis:** every report insight connects back to a next step such as reviewing food spend or adjusting a limit.

### Color philosophy
Ink navy anchors trust and academic seriousness; warm parchment keeps the workspace human; mint is the ownable FinTrack signal for healthy cash flow; saffron is reserved for budget attention and never used as decoration.

### Layout paradigm
A fixed left rail establishes a dependable workspace spine, while the content canvas uses staggered cards and wide report bands instead of a uniform grid. The dashboard opens with one strong financial pulse, then steps down into activity, budgets, and analysis.

### Signature elements
- A slim mint **FinPulse rail** running along the balance card.
- **₹ figures with compact labels** that make Indian currency the visual language, not a formatting afterthought.
- A small **insight note** on reports that translates a chart into a plain-English action.

### Interaction philosophy
Interactions should feel like editing a personal ledger: immediate, reversible, and explicitly labeled. Add and edit actions open a contained sheet-like modal; deletes require a confirmation step. Tabs preserve the page shell so the user never loses context.

### Animation
Use subtle 180–240ms ease-out transitions for cards, buttons, tab underlines, and modal entry. Bars can grow once on first view. Avoid looping motion or high-energy parallax in a financial tool.

### Typography system
Use the system stack for dependable rendering, with a serif display face fallback (`Georgia`) only for the product wordmark and the main balance figure. UI labels use a compact sans stack with generous letter spacing for overlines. Hierarchy is driven by scale and weight, not many colors.

### Brand essence
**Positioning:** FinTrack is a personal finance command center for Indian college students and young professionals who want to understand daily spending before it becomes a problem.

**Personality:** grounded, observant, quietly confident.

### Brand voice
Headlines are direct and specific. CTAs sound like useful next actions rather than marketing slogans.

- “Make your money easier to read.”
- “Review the categories that moved this month.”

### Wordmark & logo
The mark is a rounded square ledger tile with two offset mint lines suggesting a balance scale, paired with a compact `fintrack` wordmark. In code, the mark is built from CSS so it stays sharp at every size.

### Signature brand color
**Fin Mint `#55D6B0`** — used for positive balance, active states, and the visual cue that the system has understood the user's data.

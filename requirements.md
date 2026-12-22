# FinTrack requirements

## Product identity

- Product name: FinTrack — Personal Financial Tracking System.
- College project context: final-year submission for Swami Vivekanand Mahavidyalay, Latur.
- Audience: Indian users managing everyday personal finances.
- Currency: Indian Rupees (INR) with `₹` displayed throughout.

## Required capabilities

- Secure login entry using the managed Manus OAuth flow.
- Dashboard overview with income, expenses, balance, savings progress, and recent activity.
- Day-to-day transactions with add, edit, delete, search, and type/category metadata.
- Categories including Food, Transport, Bills, Shopping, Health, Education, and Entertainment.
- Monthly budget setup with category limits.
- Budget progress indicators and warning states when spending approaches or exceeds a limit.
- Analyzed reports with category breakdowns, trend context, and plain-language insights.
- Responsive layout suitable for desktop project demonstrations and smaller screens.

## Experience rules

- Logged-out users see a branded security-focused login page; no fake user or dev-only auth bypass is shown.
- Authenticated users see the dashboard shell and can move between Overview, Transactions, Budgets, and Reports without losing context.
- Destructive actions are visually separated and require an explicit confirmation state.
- Default content is realistic seed data for demonstrating the college project; all amounts are formatted with the INR locale.

## Technical constraints

- Use the initialized managed React/Express/tRPC/Drizzle Webdev project.
- Preserve the starter Manus OAuth/session implementation and `webdev_app_session` cookie contract.
- Keep route manifest available at `/manus-routes.json`.
- Do not expose secrets in the client bundle.

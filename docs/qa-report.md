# Local Services Marketplace — QA report

**Release verdict: not signed off.** Scope: live public read checks and static/build checks on checkout based on `49c4219`. The live Render revision was supplied by the owner, not independently verified. No production writes performed.

## Executed checks

| Check | Result | Evidence |
|---|---|---|
| Direct navigation to `/login`, `/register`, `/forgot-password` | Pass (render only) | Live forms rendered; Google button visible. No successful form submission inferred. |
| GET `/api/categories` | Pass | Eight expected categories returned. |
| GET `/api/listings` | Pass with defect | 60 visible listings; duplicate demo offers below. Not equivalent to a Supabase demo count. |
| Category and pagination | Pass for one case | `categoryId=1&page=2&pageSize=1` returned one plumber listing and page metadata. |
| `/dashboard/browse` anonymous fetch | Inconclusive | Tool extracted only Razorpay checkout text; no authenticated browser interaction. |
| Clean frontend install, lint and build | Pass | `npm ci`, `npm run lint`, `npm run build`. |
| Production dependency audit | Findings | Four high and two moderate package findings; zero critical advisories. Application impact not verified. |
| Live interactive/POST connectivity | Blocked | Direct sandbox curl to deployed hosts failed at TLS (HTTP 000); public page-fetch tool cannot submit forms or operate authenticated sessions. This is not an outage finding. |
| Backend build/unit and integration execution | Not run | .NET SDK absent in workspace; database and integration fixtures not available. |

## Findings by priority

- **Critical:** none confirmed, not a clean bill of health.
- **High — dependency triage:** `npm audit --omit=dev` flagged axios, follow-redirects, form-data and react-router as high; i18next and react-router-dom as moderate. Update affected dependency paths and rerun build, route, API, and auth regression checks. Severity is from npm advisory metadata, not an observed live incident.
- **Medium — confirmed live duplicate catalog:** IDs 91 and 211 share provider, title, price, and location but have 6 vs 0 reviews; IDs 92 and 212 show the same pattern. Retest with an idempotent seed and verify canonical listing preserves review/booking links before cleanup.
- **Medium — missing admin UI routes in checkout:** `frontend/local-services-app/src/App.jsx` registers dashboard, users, listings, bookings and KYC, but not review moderation or safety reports. Those pages are also absent from `src/pages`. The handoff promises both as admin panel features. Add or document the missing UI; do not infer API absence or live admin workflow behavior.
- **Medium — password reset configuration risk (static):** `AuthController.ForgotPassword` falls back to `http://localhost:5173` if `FrontendUrl` is missing. Verify deployed configuration with a controlled inbox and ensure production fails configuration validation rather than emitting localhost links. Delivery was not tested.
- **Medium — conditional privacy concern:** public listing JSON contains provider email and phone. Demo values observed; confirm consent and response contract before treating real contact details as public.
- **Low — misleading copy:** registration advertises 15+ categories while eight were returned; login advertises 100% security. Replace unsupported claims.
- **Performance risk, not a measured defect:** main JS bundle 1.64 MB minified / 418 KB gzip. Profile slow mobile cold load before assigning a user-impact severity. Memory leaks not measured.

## Execution queue and sign-off gates

| Area | Required cases | Status |
|---|---|---|
| Sign-up & verification | Customer and provider; valid/invalid/missing fields; duplicate email; whitespace/case; mismatched password; verification delivery, expiry and replay | Form render only |
| Sign-in & session | Both demo roles; wrong password, unknown email, blank values; Google success/cancel; logout; remember-me; expiry and refresh | Form render only |
| Recovery & account | Known/unknown inbox; email delivery; valid/expired/used token; profile/avatar; change password; deletion | Form render only |
| Catalog | Search, price bounds, combination filters, empty results, details, provider profile, badges, images/maps and page boundaries | Public API sample only |
| Customer | Favorites add/remove; book; cancel; invoice ownership and formatting; permitted review, duplicate review; report/block | Not run |
| Provider | Listing CRUD, uploads, rejected images; booking accept/reject/complete, invalid transitions and races; earnings; KYC | Not run |
| Realtime | Two user sessions; send/read; unread counters, reconnect, logout, duplicate delivery, blocked users | Not run |
| Admin | Sign-in; all dashboard tabs and actions; counts, roles, listings, bookings, KYC, moderation, reports; defensive role isolation | Static route inventory only |
| Payments | Test-mode successful, canceled, failed and duplicate payments; invoice and booking reconciliation | Not run |
| Deployment/data | HEAD, browser CORS, UptimeRobot, OAuth configuration; independently verify 25 customers / 25 providers / 30 listings / 41 bookings / 29 reviews | GET smoke only; exact counts unverified |
| Nonfunctional | Cross-browser, keyboard/screen reader, mobile, visual regression, offline/retry, profiling, staging load/soak, recovery | Not run |

To finish execution: enable an interactive browser runner with network access to both public origins; provide a staging target with disposable customer/provider/admin sessions and a test inbox, with Razorpay in test mode. Have the owner authenticate the admin session outside chat. Use Supabase read-only count output, not a shared database password. Keep load, destructive flows and real-money operations off production.

## Follow-up live checks

- **PASS — catalog no-match search:** `/api/listings?search=qa-no-match-78261` returned an empty array, total count zero, and no next/previous page. Browser empty-state UI not exercised.
- **PASS — listing detail read:** `/api/listings/91` returned the expected active demo listing and 6 reviews in its summary. This does not verify review submission or the full reviews list.
- **PASS — reset page without token:** `/reset-password` rendered an invalid/expired-link state with routes back to recovery and login. Actual expiry and reset submission not exercised.
- **INCONCLUSIVE — admin route:** anonymous page extraction returned only checkout text. No admin sign-in or authorization conclusion.
- **Owner-reported evidence — recovery:** browser showed preflight 204 and reset request 200; owner reported a reset-token timestamp. Inbox delivery failed per owner, and provider failure has not been confirmed. This is not an automated end-to-end pass.
- **Owner-supplied user inventory:** 25 demo customers and 25 demo providers listed; not independently queried. No row in the supplied export is marked admin. Credentials were not used or saved in this report.

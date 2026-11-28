# Current verified evidence — 28 November 2026 (supersedes older status notes below)

This is a read-only evidence update based on the public GitHub repository, its source files, pull-request metadata and GitHub Actions job logs. It is **not** a claim that the deployed service or live database was tested.

## Repository and source of truth
- Repository: [nurulabir064/nexora-ecommerce](https://github.com/nurulabir064/nexora-ecommerce) (public; default branch `main`).
- Latest `main` commit inspected: `9a7aea3feac2b8ad49cafefe4bc1217689adb69b` (20 Nov 2026, 06:36 UTC; reverts an accidental preview helper).
- Root `package-lock.json` is present (lockfile v3); CI installs with `npm ci`.
- Do not confuse this e-commerce repository with the separate `nurulabir064/nexora-restaurant` repository.

## Verified GitHub Actions evidence
- Main commit `9a7aea3`: [run 44689008906](https://github.com/nurulabir064/nexora-ecommerce/actions/runs/44689008906) completed successfully. Job steps for dependency install, production dependency audit, tests and frontend production build all succeeded; test log reports **11 passed, 0 failed** and production audit reports **0 vulnerabilities**.
- PR #2 `test/admin-api-access-coverage`: [run 44398867235](https://github.com/nurulabir064/nexora-ecommerce/actions/runs/44398867235) completed successfully; test log reports **15 passed, 0 failed**. PR #2 remains open and unmerged.
- PR #4 `feat/customization-draft-save-export`: [run 44689582244](https://github.com/nurulabir064/nexora-ecommerce/actions/runs/44689582244) completed successfully; test log reports **22 passed, 0 failed**, production audit reports **0 vulnerabilities**, and frontend build succeeded. PR #4 remains open and draft.
- These test counts belong to different commits/branches. They must not be added together or described as the main-branch test count.
- Logs include a Node.js `punycode` deprecation warning and a GitHub Actions warning that `actions/checkout@v4` and `actions/setup-node@v4` target Node.js 20, which is deprecated on the runner. These warnings did not fail the cited runs.

## Pull-request state
- PR #2: open, not merged; adds HTTP-level admin API access-control coverage.
- PR #3: open, draft; adds the local-only customization studio preview.
- PR #4: open, draft; adds local save/import/export and applied browser preview. Its description says it supersedes PR #3; it does not make PR #3 disappear automatically. Review and close/consolidate #3 only after comparing the final diff.
- No PR is reported as merged unless GitHub metadata says `merged=true`.

## Source-level implementation (not runtime proof)
- React/Vite/Tailwind storefront, Express 5 API and Mongoose models are present.
- Main source contains customer authentication, role checks, Zod request validation, HttpOnly JWT session cookies, CSRF middleware, Helmet and rate limiting.
- COD order creation recalculates totals on the server, conditionally decrements stock, increments coupon use, creates the order and clears the cart inside a MongoDB transaction. The order model has a per-user unique idempotency-key index. Transaction behavior still needs a replica-set-backed integration test.
- The standalone `demo/` checkout is explicitly non-functional; the React checkout has an API-backed source implementation but is not yet proven by an end-to-end browser/database run.
- In `StoreContext.jsx`, failed initial account sync keeps `syncReady=false`; later cart and wishlist writes currently swallow errors with empty catches. Add visible sync state/retry and test overlapping updates.
- In `StorePages.jsx`, shop search/sort controls do not have explicit labels and category filter buttons do not expose selected state (for example `aria-pressed`). Admin product fields use placeholders rather than associated visible labels. These are source-review findings; no screen-reader or keyboard audit has been run.

## Hosting and database status
- `render.yaml` declares a Render web service named `nexora-store`, region `singapore`, plan `free`, health path `/api/health`, Node `26.13.1`, and private variables `MONGODB_URI`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`; JWT and CSRF secrets are configured for generation.
- A Blueprint declaration is **not** evidence that a Render service is connected, deployed, running or configured correctly. No current Render dashboard/log/secret evidence was available during this review.
- The exact public URL and `GET /api/health` response were not verified in this run. The execution environment could not resolve the supplied `nexora-store-disp.onrender.com` hostname, so that failure is inconclusive about the service itself.
- MongoDB Atlas project `NEXORA` and cluster `nexora-cluster` were verified through the connected Atlas integration on 28 Nov: cluster is unpaused, on AWS `AP_SOUTHEAST_1`, and its standard connection metadata includes a replica-set configuration. The `nexora` database is reachable through the Atlas integration and contains 8 collections. Read-only counts: users 1, products 8, categories 5, carts 1, wishlists 0, orders 0, coupons 0, reviews 0. This verifies Atlas-side reachability and provisioned data, **not** that the Render service is using the same URI or can authenticate. No checkout transaction was executed.
- Atlas DB user `nexora_app` has `readWrite` on database `nexora`. The project IP access list currently contains `0.0.0.0/0` with comment `NEXORA Render temporary access; restrict later`. This permits connections from any IPv4 address and is a security risk; restrict it to the hosting provider's required outbound IP ranges when confirmed. Atlas currently reports no open alerts.
- Historical Render/Atlas authentication errors must be rechecked in current Render logs before treating them as current.

## Release decision
**Not production-ready.** CI evidence is positive, but deployment/database connectivity, API/database integration, full customer/admin browser flows, responsive QA and accessibility checks remain unverified. Do not accept real orders or payments until these gates pass.

---

# NEXORA — Verified project status

Last source inspection: 14 November 2026. This is a source-code review, not a successful production deployment or end-to-end test report.

## Implemented in source

- React + Vite + Tailwind storefront with home, shop, cart and wishlist screens.
- Storefront product catalogue and categories are fetched from the Express API through TanStack Query; the UI maps MongoDB product documents into card/detail data.
- Guest cart and wishlist are stored locally; after sign-in, guest selections merge with the customer’s server cart/wishlist and signed-in changes synchronize to MongoDB. Cart line quantities are capped at 20 in the UI; the API revalidates available stock when the signed-in cart is saved and again during checkout.
- Express 5 API with product/category listing, customer registration/login/logout/session lookup, CSRF token issuance and validation.
- Mongoose models for users, products, categories, carts, wishlists, orders, reviews and coupons.
- Server-side cart validation, COD checkout with server-calculated prices/shipping/discounts, transactional stock decrement and order history.
- Admin-protected API routes and dashboard UI for overview, product create/edit/archive, category create/archive, customer listing, order status transitions, coupon create/disable and review publish/unpublish.
- Argon2id password hashing, HttpOnly session cookie, role checks, Helmet, request validation, rate limiting and error handling.
- Render Blueprint configuration for a single-origin deployment, currently set to the Free plan to avoid unapproved paid hosting.
- Health endpoint reports the actual Mongoose connection state rather than always claiming the database is connected.

## Not complete / not verified

- Frontend home, shop, dedicated product details, cart, wishlist, checkout, account, order history and admin screens are implemented in source but still need browser/API integration tests. Product cards now consistently navigate to the dedicated Product Details route; obsolete modal code has been removed.
- Guest-to-account sync now gates writes by the active account identity to avoid an initial render overwriting the account cart before the merge completes; this fix still needs runtime verification.
- Signed-in cart/wishlist synchronization is implemented in source but still needs runtime and multi-account testing.
- COD checkout form accepts optional coupon codes; order history includes server-authorized order details. Customer display-name editing is implemented. Email changes are intentionally disabled until an email-verification flow exists.
- Product details include image selection, stock-aware quantity selection, wishlist/cart actions, published customer reviews, and a review submission form gated by the customer’s delivered order history. Cart also exposes unavailable saved items for removal and blocks checkout while product/stock issues remain. The standalone demo checkout is intentionally non-functional; it does not create a server order or take payment. Use the React storefront for the API-backed flows.
- No online payment, bKash/Nagad integration, shipping-provider integration, email/SMS, password reset, email verification or image-upload service is connected.
- Dependency-free unit tests cover CSRF middleware edge cases, Bangladesh support-contact normalization and WhatsApp order-link encoding (6/6 passing); API/database integration, browser, accessibility, load and penetration tests have not been run.
- Dependencies could not be installed in the current environment: `npm install --ignore-scripts --no-audit --no-fund` timed out and the npm cache has no required packages; frontend production build and runtime verification therefore remain unverified.
- A private `nurulabir064/nexora-ecommerce` GitHub repository exists, but the current source package has not been pushed to it. No MongoDB Atlas database, Render service, public HTTPS URL or production seed run has been configured/verified.

## Source checks actually performed

- Inspected frontend routes, components, API client, local state, backend app, auth/product/cart/order/admin routes, models, seed script and deployment configuration.
- `node --check` passed for all backend `.js` source files using the available Node.js 22.16.0 runtime.
- Updated frontend catalogue screens to fetch products/categories from the API; added a dedicated API-backed product detail route, image gallery, stock-aware quantity selection, published review display, unavailable-cart-item recovery and checkout gating, alongside auth/session, signed-in cart/wishlist sync, COD checkout submission, profile-name editing, order detail and expanded admin screens.
- Updated the API health endpoint to return HTTP 503 while MongoDB is disconnected.
- `npm install --ignore-scripts --no-audit --no-fund` and a bounded retry did not complete because this environment cannot resolve `registry.npmjs.org`; `npx node@26.13.1` also could not complete. No successful frontend build or dependency/runtime test is claimed.
- TypeScript's JSX/JavaScript transpile parser reported no syntax diagnostics across 38 frontend and backend source files; this is a syntax check, not a Vite build or type check. Root/frontend/backend package JSON and `render.yaml` also parse successfully.

## Release decision

**Not production-ready.** The main customer catalogue, authentication, cart/wishlist sync and COD order submission now have frontend source integration, but they have not been built or tested end-to-end. Automated tests and live infrastructure remain release blockers; several advanced account and review features are intentionally out of scope for this iteration. Do not accept real orders or payments.


## Order handling and store contact (2026-11-14)
- Customer checkout creates an Order document inside the MongoDB transaction; the server validates current stock and price, decrements stock, and clears the cart in the same transaction.
- Admin-only `GET /api/admin/orders` lists recent orders with customer account details; order records include the delivery phone/address and item/price snapshots.
- Admin overview and order list now refresh every 30 seconds while the dashboard is open.
- Admin order rows include a tap-to-call link for the customer's delivery phone. The dashboard also exposes the store contact number `01304302201` by phone and WhatsApp links.
- The customer order-success panel offers a WhatsApp click-to-chat link with the order number and total prefilled. The customer must tap Send; this is not an automatic WhatsApp notification.
- Orders are stored in MongoDB and visible in the admin dashboard after successful deployment with a configured MongoDB replica-set connection. This behavior has not been runtime-tested against a live database yet.


## Payment accounting correction (14 November 2026)
- COD orders remain `pending` after delivery status is set. Admin must explicitly confirm cash collection before the payment status becomes `paid`; revenue reporting counts only paid orders. This prevents delivery status from being treated as payment evidence. The source change is syntax-checked but awaits live database/API verification.


## Additional source hardening (14 November 2026)
- Admin coupon updates now validate the merged coupon state, including start/expiry ordering and the 100% percentage cap; empty coupon patches are rejected.
- Admin review moderation updates the review publication state and product rating aggregate in one MongoDB transaction.
- Public review listing validates product IDs and only returns reviews for active products. Review submission verifies both a delivered order and an active product; the product page now exposes a verified-order review form.
- Admin product/category image URLs are restricted to HTTPS. Cookie SameSite configuration is validated, and `SameSite=None` is rejected outside production HTTPS.
- These source changes passed syntax parsing; runtime/database behavior still requires target-environment tests.


## Latest source QA pass — 14 November 2026
- Hardened CSRF middleware so mismatched UTF-8 byte lengths return HTTP 403 instead of allowing `timingSafeEqual` to throw on malformed Unicode input.
- Added four dependency-free CSRF middleware tests. Full root test suite: **6/6 passed**.
- Backend `node --check`: passed for all backend JavaScript files.
- TypeScript transpile parser: **38 JS/JSX files, 0 diagnostics**.
- Root/frontend/backend package manifests parsed as JSON; `render.yaml` parsed as YAML; common private-key, cloud-key, GitHub-token and credentialed MongoDB URI patterns were not found in source files.
- ZIP integrity check passed. These checks do not establish a production build, API/database integration, browser behavior or deployment readiness.

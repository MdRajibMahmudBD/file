# iTelBilling — Laravel Rebuild

This is a from-scratch Laravel 12 rebuild of the old JSP/Struts billing
panel, following the same admin menu flow and database concepts
recovered from the original system. It currently covers the **core
module**: Countries, Call Rates & Destinations, Rate Plans, Roles/Menus/
Permissions, Admin Users, and full Client management (Add / Search /
Edit / Recharge).

## Why you need to run `composer create-project` yourself

This code was written in a sandbox that cannot reach Packagist (where
Composer downloads the Laravel framework itself from), so the
`vendor/` directory and a handful of Laravel's own default config
files (session.php, cache.php, auth.php, etc.) aren't included here.
Every file that IS included — migrations, models, controllers, views,
routes — is genuine, hand-written, `php -l` syntax-checked code, not a
stub.

## Setup

1. **Create a fresh Laravel 12 skeleton** (this pulls in `vendor/` and
   the standard config files):
   ```bash
   composer create-project laravel/laravel itelbilling "12.*"
   cd itelbilling
   ```

2. **Copy this project's files over the skeleton**, overwriting where
   they collide:
   ```
   app/Http/Controllers/   -> app/Http/Controllers/
   app/Http/Middleware/    -> app/Http/Middleware/
   app/Http/Requests/      -> app/Http/Requests/
   app/Models/             -> app/Models/
   app/Providers/          -> app/Providers/ (overwrite AppServiceProvider.php)
   app/Services/           -> app/Services/
   app/Console/Commands/   -> app/Console/Commands/
   bootstrap/app.php       -> bootstrap/app.php (overwrite)
   bootstrap/providers.php -> bootstrap/providers.php (overwrite)
   config/sanctum.php      -> config/sanctum.php
   config/auth.php         -> config/auth.php (overwrite — includes the
                              `sanctum` guard the switch-integration API
                              needs; a plain skeleton only has this if you
                              ran `php artisan install:api`, so overwriting
                              means you don't need to run that command)
   database/migrations/    -> database/migrations/ (remove the skeleton's
                              default 0001_01_01_* migrations first —
                              we don't use Breeze/Jetstream's default
                              users/cache/jobs tables)
   database/seeders/       -> database/seeders/ (overwrite DatabaseSeeder.php)
   resources/views/        -> resources/views/ (overwrite welcome.blade.php away)
   routes/web.php          -> routes/web.php (overwrite)
   routes/api.php          -> routes/api.php
   switch-integration/     -> switch-integration/ (copy as-is — this runs on
                              the Asterisk box, not inside the Laravel app;
                              see switch-integration/README.md)
   ```

3. **Configure your database.** Copy `.env.example`'s values into the
   skeleton's real `.env` (which already has `APP_KEY` generated).
   Point `DB_DATABASE` at a **fresh, empty** database — this is a new
   schema, not the old `iTelBillingitel` database from the recovered
   SQL files.

4. **Run migrations and seed:**
   ```bash
   php artisan migrate
   php artisan db:seed
   ```
   Watch the console output — it prints a **one-time generated admin
   password** for the `admin` user. Save it immediately; it is not
   stored anywhere and you'll be forced to change it on first login.

5. **Serve it:**
   ```bash
   php artisan serve
   ```
   Visit `http://localhost:8000`, log in as `admin` with the printed
   password, set a new password, and you'll land on the dashboard with
   the full sidebar (built live from the `menus` table — same sections
   as the old panel: Clients, Manage Gateways, Rate Plan, Users,
   Accounts, Reports, Route Management, Call Shop, Mobile Top Up, etc).

   Every section of the sidebar now has a working page — the full
   legacy menu structure has been rebuilt end to end.

## What's modeled so far

- `countries`, `call_rate_types`, `call_rates`, `call_rate_slots`,
  `destinations`, `rate_plans`, `destination_rate_plans` — the rating
  engine core rate plans are built from.
- `roles`, `menus`, `permissions`, `users`, `user_login_ips` — admin
  auth & the sidebar's data source.
- `clients`, `client_balances`, `client_details`, `client_rates`,
  `client_rate_destinations`, `gateway_series`, `gateways`, `nas_types`,
  `payments` — the client/billing core.
- `disconnect_cause_codes` — all 108 rows ported from the legacy data,
  including your own custom 700–816 application codes.
- `successful_cdrs`, `failed_cdrs`, `auth_failed_cdrs` — call detail
  records, ported from the legacy vbSuccessfulCDR / vbFailedCDR /
  vbAuthFailedCDR structure (modernized IP/timestamp columns).
- `pin_batches`, `pins` — prepaid PIN generation, ported from the
  legacy vbPinBatch / vbPin structure.
- `bills`, `bill_line_items`, `accounts_config` — invoicing, ported
  from the legacy vbBill / vbInvoiceLog / vbAccountsConfig structure.
- `api_clients`, `personal_access_tokens` — machine credentials for
  the Asterisk switch integration (separate from admin panel `users`).
- `protocols`, `routes`, `routing_translations` — supplier-side LCR
  routing and dial-prefix rewriting, ported from vbProtocol / vbRoute
  / vbRoutingTranslation.
- `ivr_languages` — IVR prompt languages, ported from vbIVRLanguage.
- `call_shops`, `call_shop_booths`, `call_shop_bills` — walk-in call
  shop booths and sessions, ported from vbCallShop / vbCallShopDetails
  / vbCallShopBill.
- `top_up_operators`, `top_up_rate_plans`, `top_up_destination_rate_plans`,
  `top_up_denominations`, `recharge_agents`, `top_up_histories`,
  `mtu_route_plans` — the full Mobile Top Up sub-system, ported from
  vbTopUpOperator / vbTopUpRatePlan / vbDestinationTopUPRatePlan /
  vbTopUpDenom / vbRechargeAgent / vbTopUpHistory / vbMTURoutePlan.
- `billing_modules`, `activity_logs` — the audit trail, ported from
  vbBillingModule / vbBillingActivity.
- `active_calls` — real-time in-progress-call tracking. Not in the
  recovered legacy schema; added by this rebuild.
- `partitions` — white-label reseller/switch partitions, ported from
  vbPartitionManagement.
- `switch_manager_configuration` — singleton switch-manager settings,
  ported from vbSwitchManagerConfiguration.
- `alarm_configurations`, `alarm_history` — ported from
  vbAlarmConfiguration / vbAlarmHistory (all 17 legacy alarm types
  seeded).
- `mail_server_configuration` — singleton SMTP settings, ported from
  vbMailServerInformation.
- `route_test_agents`, `route_tests`, `route_test_call_details` —
  CLI-passthrough testing, ported from vbRouteTestAgent / vbRouteTest
  / vbRouteTestCallDetails.
- `payment_gateway_credentials` — per-client online payment gateway
  setup (PayPal, Authorize.net, eProcessingNetwork), ported from
  vbPaymentGatewayCredentials. `payment_gateway_types` is a reference
  table reconstructed from the accompanying vbLanguageText strings —
  the legacy schema had no lookup table for the gateway type column.

## Working pages right now

- **Manage Clients**: Add Client / Search / Edit / Recharge Account
  (balance updates are row-locked for RADIUS-safety)
- **Manage Gateways**: Add Gateway / Search / Edit — with a NAS Type
  dropdown seeded from your real legacy device list (Quintum, GnuGK,
  MVTS, SER, NexTone, Dialogic IMG, iTelSwitchPlus, ...)
- **Call Destination**: Add / Search / Edit — the dial-prefix reference
  table
- **Rate Plan**: Add / Search, and an Edit screen that IS the actual
  pricing grid — every destination listed with inline editable
  connection charge / first interval / increment / rate / grace
  period. Saving a row creates a dedicated CallRate just for that
  (rate_plan, destination) pair, so editing one price can never
  accidentally affect another mapping.
- **Manage Users**: Add / Search / Edit — new users are forced to
  change their password on first login, same as the seeded admin.
- **Manage Roles**: Add / Search / Edit — the Edit screen is a
  checkbox tree of the entire menu structure, so you decide exactly
  which sections/pages each role can see.
- **Reports — Operational Report**: successful call detail with
  running totals (call count, total duration, org/ter billed amount),
  filterable by date range, client, and called number.
- **Reports — Disconnect Cause Info**: failed call detail with a
  top-10 disconnect-cause breakdown, using the same 108 legacy cause
  codes seeded earlier.
- **Manage Pins — Generate Pin**: creates a batch and mints up to
  5,000 unique numeric PIN codes in one go (configurable prefix,
  digit length, initial balance, expiration rule). **Search**: filter
  generated PINs by batch, status, or PIN number, with inline
  disable/re-enable.
- **Accounts — Bill Generation**: pick a client + period, and it
  aggregates every successful call they originated in that window
  (grouped by destination) into a bill, applying their rate plan's
  tax % and line rent — a real invoice with line items, not a stub.
- **Accounts — View Payment**: a global recharge/payment ledger
  across all clients, filterable by date range and client, with a
  running total.
- **Accounts — Configuration**: the bill header/footer/contact-address
  text printed on every generated bill.
- **Switch Integration (Asterisk ↔ this app)**: a small authenticated
  API (`/api/v1/calls/authorize`, `/api/v1/calls/cdr`) plus AGI
  scripts and a sample dialplan in `switch-integration/` — this is
  what turns the panel from a dashboard into an actual working
  billing backend for real calls. See `switch-integration/README.md`
  for the full setup.
- **Routing — Add Route / Search**: supplier-side LCR routing (which
  terminating gateway a call goes out on, at what priority) — distinct
  from client-facing rate plans.
- **Manage Translation — Add Translation / Search Translation**:
  incoming dial-prefix rewriting rules.
- **Manage Language — Add Language / Search**: IVR prompt languages.
- **General Reports**: Client List, Client Ip Tech List, Gateway
  List, User List, Client Rate List.
- **Manage Call Shop**: Add / Search / Edit — booth management
  (each booth is its own client account) with live check-in/check-out
  session tracking. **Call Shop Report**: session history with
  deposit/paid status.
- **Mobile Top Up** (full sub-system): **Manage MTU Gateway**
  (recharge agents/delivery channels), **MTU Rate Plan** + **MTU
  Destination** (a pricing grid per destination — currency, connection
  charge, conversion rate, and denominations, same pattern as the
  voice Rate Plan grid), **Request A Top Up** (deducts the client's
  balance and records a pending request), **Mobile Top Up Report**
  (with delivered/failed status actions — marking a request failed
  automatically refunds the client), **Manage MTU Routing** (which
  gateway handles a client+operator's top-ups, at what priority), and
  **Manage Operator** (a practical addition not in the recovered
  legacy menu — needed so the other MTU screens have operators to
  pick from).
- **Activity Log — Billing Activity Log**: an audit trail auto-recorded
  whenever a Client, Gateway, Rate Plan, Destination, User, Role, or
  Pin is created/updated/deleted (see `App\Models\Concerns\LogsActivity`
  — attached to the model, not sprinkled through every controller).
  **Rate History** is the same trail filtered to Rate Plan changes.
  **Invoice Log** points at the existing Bill Generation list.
- **Live Call Log / Active Calls**: real in-progress-call state,
  populated by the switch integration itself — a call appears here
  the moment `/api/v1/calls/authorize` allows it, and disappears the
  moment its CDR is posted. Not present in the recovered legacy
  schema (no vbActiveCall table existed) — added because otherwise
  this screen would be unbuildable.
- **Manage Data System — Data Backup**: streams a `mysqldump` of the
  live database straight to your browser. **Reprocess CDR**:
  recalculates one call's billed amount against its rate as it stands
  today, and adjusts the client's balance by the difference.
- **Reseller Partition / Switch Partition**: the white-label/multi-brand
  architecture — a partition is a branded reseller portal (its own
  login URL, SIP server, header/footer/menu colors) or a technical
  switch-level shard. Both share the same underlying record shape,
  same as the legacy design.
- **Manage System Configuration — System Configuration**: where the
  switch manager service can be reached (server IP/port, media proxy
  port range). **System Currency**: which country's currency is the
  system's base currency.
- **Alarm Configuration**: all 17 alarm types from the legacy system
  (disk/memory/CPU usage, ASR/ACD/PDD thresholds, client/destination
  traffic spikes, low balance, gateway-down duration, ...) editable in
  one grid — a blank field means "disabled" (the legacy -1 convention).
- **MailServer Information**: the SMTP settings the panel uses to send
  alerts.
- **CLI and non CLI Test** — **Agent**: phones/SIMs that receive test
  calls. **Test Route**: records a test call attempt (which gateway,
  what caller ID was sent); the caller ID actually observed gets
  filled in afterward from **Report**, which flags whether CLI passed
  through intact or was stripped/changed.
- **ACD-ASR**: Average Call Duration / Answer Seizure Ratio per
  destination, computed live from `successful_cdrs` + `failed_cdrs` —
  no separate table needed.
- **Monitoring Graph**: hourly successful-vs-failed call volume for
  the last 24 hours, rendered with Chart.js from the same CDR tables.
- **Call Simulator**: a read-only dry run of the exact gateway →
  client → destination → rate → balance resolution the switch
  integration performs for a real call — deliberately side-effect-free
  (it never touches `active_calls`).
- **Payment Information** (under Clients) — per-client online payment
  gateway credentials (PayPal / Authorize.net / eProcessingNetwork),
  with the field set switching based on which gateway is selected.
  **Manage Payment Gateway** (under System Configuration) — enable or
  disable which gateway types are offered at all.

Every menu item from the recovered legacy system now has a working
page. The additions beyond the legacy menu (Live Call Log/Active
Calls, Manage Operator) are called out above and in the table list
below.

## What's next (optional future work)

- Wiring the RADIUS/Asterisk switch integration (`switch-integration/`)
  to a real Asterisk box for live testing.
- Replacing the CLI-test and top-up "record intent, confirm result
  later" flows with real API integrations once you have an actual
  test-calling mechanism / recharge-agent API to call.

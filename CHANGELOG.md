## [2.0.0] - 2026-12-28

### Upgrading from 1.x

- This release requires Rails 8.1.4.1 or later in the 8.x series. Upgrade Rails first. Rails 7.2 and 8.0 have reached the end of security support. See [the Rails security release](https://rubyonrails.org/2026/11/4/Rails-8.0.5.2-and-8.1.4.1-have-been-released) and [maintenance policy](https://rubyonrails.org/maintenance).
- No migrations or changes to existing packs are required. You can keep `wallets` 0.4.2 or 0.4.3, or upgrade to 0.5.x.
- For Stripe, pair Pay 12.5 with `stripe ~> 21`, Pay 12.3 or 12.4 with `stripe ~> 20`, and the supported earlier Pay versions with `stripe ~> 19`. The test matrix exercises each pairing.

### Added

- A credit pack can name an existing Stripe product with `stripe_product "prod_…"`. Checkout uses the catalog description and the amount and currency configured in the pack. A shared Stripe account can now use a stable product ID for invoice routing. The default still uses inline product details. This setting affects future checkouts only.

## [1.2.0] - 2026-10-26

### Added

- **Pay 12 support.** The `pay` dependency is now `>= 11.6.2, < 13.0`, except 12.0.0 and 12.1.0. Those two releases accept forged Paddle Billing and Lemon Squeezy webhooks when no signing secret is set ([GHSA-5p37-w3f3-55pm](https://github.com/pay-rails/pay/security/advisories/GHSA-5p37-w3f3-55pm), [GHSA-6mr3-672j-v5hf](https://github.com/pay-rails/pay/security/advisories/GHSA-6mr3-672j-v5hf)), and a forged subscription webhook would mint plan credits. Pay 12.1.1 fixes both. Pay checks processor gem versions at boot: Pay 12.3 needs `stripe ~> 20` (from `~> 19`) and, if you use Paddle, `paddle ~> 3` (from `~> 2.5`), which requires Ruby 3.3+. Pay 12.1.1 to 12.2 keep Pay 11's `stripe` and `paddle` versions. Pay 12 ships no new migrations, so there is no schema change. A scheduled Paddle Billing pause and Stripe's `paused` status, which Pay 12.2 reads differently, need no change: the first keeps awarding credits until the pause starts, and the second awards none. Based on #47 by @krzyzak.

### Changed

- **Lemon Squeezy cancellations take effect when the subscription ends, on Pay 11 and Pay 12.** Lemon Squeezy records `cancelled` (Pay 12 stores `canceled`) at the cancel request, while the customer has paid until `ends_at` and can still resume. It records `expired` when the subscription ends, and also when a failed dunning ends (`past_due`, `unpaid`, `expired`). The cancellation handling now runs on `expired`, or on a cancellation whose `ends_at` has passed: the fulfillment stops at `ends_at`, and plans with `expire_after` expire the subscription's credits. Stripe, Paddle and Braintree are unchanged: they record `canceled` only at the end. Before, this handling never ran for Lemon Squeezy. Pay 11 stores `cancelled`, and the check matched only `canceled`. `stops_at` already followed the billing period, so only `expire_after` was skipped. On Pay 12, the check would have matched at the cancel request and expired credits that a resume cannot restore.
- **A cancelled Lemon Squeezy subscription keeps its recurring credits until `ends_at`**, as Stripe and Paddle subscriptions do while a cancellation at the end of the period is pending. Before, credits on a shorter cadence than billing (for example daily credits on a monthly plan) stopped at the cancel request. A cancel request never starts an initial award. When you deploy this release, a Lemon Squeezy subscription in its cancellation grace period with an overdue fulfillment gets one catch-up period at the next job run, as a Stripe subscription does.
- **A Lemon Squeezy pause depends on the status only.** Pay 11 stored the pause's resume time in `pause_starts_at`, and Pay 12 never clears that column. Without this change, a Lemon Squeezy subscription that was paused when you moved to Pay 12 got no more credits after it resumed.

### Upgrading to Pay 12

- **Lemon Squeezy rows.** Pay's [12.0 upgrade guide](https://github.com/pay-rails/pay/blob/main/UPGRADE.md#lemon-squeezy) gives two ways to rewrite the rows that Pay 11 synced. With either way, also run its line that moves the old pause value: `Pay::LemonSqueezy::Subscription.where.not(pause_starts_at: nil).find_each { |s| s.update_columns(pause_resumes_at: s.pause_starts_at, pause_starts_at: nil) }`.
  - `find_each(&:sync!)` reads each subscription from Lemon Squeezy again and saves it with callbacks. A row that Lemon Squeezy now reports as `expired` moves to `expired` and runs the cancellation handling. On plans with `expire_after`, its credits expire at `ends_at` plus the `expire_after` duration, which has already passed for most of these rows. A row that is still `cancelled` becomes `canceled` and keeps its credits until Lemon Squeezy sends `expired`. Rows that Pay 11 already stored as `expired` get no handling.
  - The `update_all` variant skips callbacks. It changes no fulfillment or credit, and the handling runs when Lemon Squeezy next sends `expired`.
- **Checkout helpers.** `CreditPack#create_checkout_session` and `CreditSubscriptionPlan#create_checkout_session` call Pay's `checkout`. On Pay 12, a Stripe failure there raises `Pay::Stripe::Error`, not `Stripe::StripeError`, so rescue `Pay::Error` around the helpers (the Stripe error is the `cause`). Stripe 20 (Pay 12.3) no longer takes `payment_method_types`, so pass `allowed_payment_method_types` to `CreditPack#create_checkout_session` instead.

### Tests

- CI runs the suite against Pay 12.3 (`rails-7.2` and `rails-8.1`, now pinned to `pay ~> 12.3`), Pay 12.2 (new `pay-12-stripe-19` appraisal: Pay 12.1.1 to 12.2, `stripe ~> 19`, `paddle ~> 2.6`, Rails 8.1), the latest Pay 11 (new `pay-11` appraisal, Rails 8.1) and the Pay 11.6.2 floor. Pay 12.3's `paddle ~> 3` needs Ruby 3.3+, so Ruby 3.2 runs `pay-12-stripe-19`, `pay-11` and `pay-minimum`. `pay-minimum` now pins Rails 7.2 and is the literal Ruby 3.2 / Rails 7.2 / Pay 11.6.2 minimum that the PostgreSQL and MySQL minimum jobs run.
- The Lemon Squeezy tests go through Pay's own `sync`, so each Pay line maps the statuses itself: a trial, a cancel request and a resume, a cancellation that ends in `expired`, a failed dunning, recurring credits before `ends_at`, and a pause that Pay 11 wrote. The Paddle Billing scheduled pause and Stripe `paused` tests check Pay's `paused?` per Pay version.
- The development Gemfile adds `ostruct`: braintree requires it without declaring it, Ruby 4.0 no longer ships it as a default gem, and `paddle` 3 no longer pulls it in.

## [1.1.1] - 2026-10-19

### Fixed

- The install and upgrade migrations (and the demo app's) pick `jsonb` for JSON columns on PostgreSQL under either of its adapter names: `PostGIS` (activerecord-postgis-adapter) was getting plain `json`. Same fix as wallets 0.4.3.

## [1.1.0] - 2026-10-18

### Added

- `pricing_plan` in `subscription_plan` blocks: take a plan's Stripe price IDs from the [`pricing_plans`](https://github.com/rameerez/pricing_plans) plan of the same (or a given) key, so prices are declared once and can't drift. Every price of the pricing plan (String or any interval Hash, e.g. `month:`, `year:`, `quarter:`) matches subscriptions. Prices are read lazily, so initializer order doesn't matter; `pricing_plans` remains an optional dependency. Combining `pricing_plan` with `stripe_price`, a missing `pricing_plans` gem, or a missing pricing plan raises the new `UsageCredits::ConfigurationError` (at boot, via `validate_pricing_plan_links!`, and on lookup).

### Fixed

- **No credit grant can vanish through a `return` out of a lock or transaction block, and the suite now proves it.** In 0.5, `Wallet#add_credits` returned from inside `with_lock`, and the plan-change handler and `FulfillmentService#process` returned from inside `transaction`; on Rails 7.0, and on 7.1 without `load_defaults 7.1`, that rolled back what the block had written without an error, while `add_credits` still returned its `Transaction`. An audit of 1.0.1 found none of those exits left (the 1.0 rewrite removed the first and turned the other two into `next`) and no new one in any `transaction`, `with_lock` or wallet command block, and 1.0 requires Rails 7.2.3.1 or newer, which commits a block left by `return`, `break` or `throw`. New tests read back the ledger rows and the cached balance that `add_credits` and `give_credits` write, and document on every supported Rails that such a block commits. Reported by Tal Gruper (@TalGruperFolloze) in #31, with a fix for the 0.5 code in #32.

## [1.0.1] - 2026-10-18

### Fixed

- **A refused `spend_credits_on` no longer poisons the wallet instance.** When the block had spent on the same wallet instance (or a caller's transaction rolled a command back), Rails left the cached balance and `ledger_revision` the command had written in memory as unsaved changes, and the next command on that instance raised `RuntimeError: Locking a record with unpersisted changes is not supported` instead of running. The fix is in `wallets` 0.4.2, which this release requires (`~> 0.4.2`); a regression test here pins the `spend_credits_on` shape.
- `InsufficientCredits` speaks of credits whichever command raised it: `deduct_credits` and transfers used to pass the core's "Insufficient balance (5 < 10)" through, while `spend_credits_on` said "Insufficient credits (5 < 10)".

## [1.0.0] - 2026-10-18

`usage_credits` is now built on top of [`wallets`](https://github.com/rameerez/wallets), our append-oriented, multi-asset ledger core. The credits-focused DX you know is unchanged — same `has_credits`, `spend_credits_on`, `give_credits`, packs, subscriptions, and Pay integration — but the expiration-aware allocation ledger, balance math, row-level locking, and transfer machinery now live in a shared, independently tested core.

### Added

- New runtime dependency: `wallets` (`~> 0.4.0`), installed automatically with the gem
- Upgrade generator for existing installs: `rails generate usage_credits:upgrade` creates an in-place, re-runnable migration that preserves all existing ledger data. Before touching the schema it rejects duplicate owner wallets or fulfillment sources, partial polymorphic references, orphaned ledger or Pay sources, invalid ledger amounts/allocations, incompatible key types, reserved-index collisions, and interrupted transfer schemas with actionable diagnostics.
- Wallet-to-wallet credit transfers via the underlying wallets layer (`usage_credits_transfers` table), with expiration-preserving semantics by default
- `UsageCredits::Transfer` model, plus `transfer_in` / `transfer_out` transaction categories

### Changed

- **Schema** (handled by the upgrade migration for existing apps): wallets gain an `asset_code` column (default `"credits"`) and a `ledger_revision` counter (`bigint`, default `0`); one wallet per owner per asset is now enforced with a unique index; `balance` / `amount` / `credits_last_fulfillment` columns widen from `integer` to `bigint`; transactions gain a nullable `transfer_id` reference
- `UsageCredits::Wallet`, `Transaction`, and `Allocation` now subclass the `wallets` core models via its embeddability hooks (same tables as before, prefixed `usage_credits_`)
- Holds and reservations (new in `wallets` 0.4) are a wallets-level feature that `usage_credits` 1.0 does not expose. Credit wallets keep no holds and run no hold SQL, `credits` keeps its floored contract, and `credit(hold:)`, `credit(available_at:)`, `debit(from:)`, `hold` and `reserve` raise `Wallets::HoldsNotEnabled` on a credits wallet. Apps that need pending credits use `wallets` directly, side by side.
- Every wallet command (`give_credits`, `add_credits`, `deduct_credits`, `spend_credits_on`, transfers, and the cancellation expiry and refund debits that Pay events trigger) runs in its own savepoint: a command that fails leaves no rows behind and reports no success callbacks, even when the caller rescues the error and commits. Inside `transaction(joinable: false)`, `credits_added`, `credits_deducted`, `low_balance_reached` and `balance_depleted` fire when that inner transaction completes, not at the outer commit.
- `insufficient_credits` callbacks fired by `deduct_credits` and by transfers now carry `held:` and `reserved:` in their metadata, always `0` because credit wallets keep no holds; the one fired by `spend_credits_on` keeps its existing payload.
- A refund webhook's clawback is one wallet command: what earlier refunds of the purchase already took and the debit for the rest are read and written under the wallet lock, at one instant, as the ledger is now, so two refund webhooks for one charge, or one handled inside a transaction that read the ledger first, never claw back the same credits twice.
- `spend_credits_on` runs its block inside that savepoint, under the wallet lock, between the affordability check and the debit, which both read the ledger at the same instant. If the block raises, or the debit is refused (because the block itself spent the credits, say), the block's own database writes roll back with the command, even when the caller rescues the error and commits its transaction. Work outside the database, such as an API call or an email, cannot be rolled back.
- With `allow_negative_balance` on and credit-pack refund debt outstanding, a `:preserve` transfer above `credits` that unexpired credits fully back now keeps their expirations instead of arriving evergreen: the fallback to a single evergreen credit (`:none`) follows the part of a transfer that is really unbacked, not the available balance.
- Every ledger change increments the wallet row's new `ledger_revision`. On MySQL the wallets core compares it to tell a stale snapshot from a current one, so a command called after its transaction already read something no longer decides on stale balances, `spend_credits_on`'s affordability check and cancellation expiry included. It moves even when the balance does not, so read neither it nor `updated_at` as a balance change.
- The wallets core's save-time `balance >= 0` validation is gone; commands enforce funding under the wallet lock instead. `credits` and the cached `balance` column both come from the floored `usage_credits` balance, so they stay at zero or above.
- `credit` reserves the keywords `hold:` and `available_at:`, and `debit` reserves `from:`. They raise `Wallets::HoldsNotEnabled` instead of `ArgumentError`, and an app that added transaction columns by those names to `additional_transaction_attribute_names` can no longer pass them through.
- Wallet creation now goes through the race-safe, idempotent `create_for_owner!` from the wallets core; an `initial_balance` is recorded as a proper ledger transaction (category `manual_adjustment`, reason `initial_balance`) instead of a bare column write, so initial balances are auditable
- Payment and subscription terms are snapshotted at checkout/fulfillment time, so delayed webhooks, refunds, renewals, and plan changes never depend on mutable initializer configuration.
- Credit-pack fulfillment/refunds and subscription fulfillment are serialized with row locks and database uniqueness constraints; successful callbacks are deferred until the outermost transaction commits.
- Pay fulfillment hooks run only after create/update commits, never after destroy commits; deleting an eligible but unfulfilled processor record cannot mint credits against a dangling source.
- Credit-pack refunds are cumulative, proportional, and idempotent under concurrent webhook delivery. If purchased credits were already spent, the refund records explicit credit debt instead of silently under-refunding; a never-fulfilled purchase cannot create debt.
- Operations evaluate dynamic costs exactly once under the wallet lock, round once at the final operation boundary, and normalize fixed/dynamic credit amounts through one strict validation path. Free operations remain ledger-free while preserving the established callback contract.
- `expire_after` now applies the snapshotted cancellation policy to credits created by that subscription, including after the configured plan is removed; unrelated credits are never shortened. The wallet owns this mutation and emits low-balance/depleted crossings when cancellation makes the expiration effective immediately.
- Persisted fulfillment cadence is parsed through the same strict duration parser as configuration and is never permitted below one second, preventing malformed metadata or a zero-period retry loop.
- Recurring Pay-backed fulfillment locks and re-checks the subscription before minting, fails closed for dangling Pay sources (including processor-specific STI type names) and unresolved plan transitions, and never awards while the processor subscription is trialing, paused, incomplete, or canceled.
- The locked subscription freshness check canonicalizes processor timestamps to the database column precision. Sub-microsecond values from processor SDKs can no longer make a just-committed callback look stale and silently suppress the initial credit award.
- Subscription lifecycle transactions now exit their blocks locally instead of using method-level `return`, preserving explicit commit semantics across the Rails 7.2-to-8.x behavior change; unrelated subscription updates also skip deferred-resume reconciliation queries.
- Credit-wallet lookup now delegates cold-cache lookup and race recovery to the wallets core's single `create_for_owner!` path instead of querying the same owner/asset association first.
- `transfer_to` and its backwards-compatible `transfer_credits_to` alias now share the complete expiration-policy signature and consistently translate core transfer failures into the `usage_credits` error hierarchy.
- Effective processor pauses use Pay's processor-specific lifecycle predicate rather than raw status (Stripe can remain `"active"` while paused). Plan changes made during a pause are snapshotted without minting, reconciled before the first resumed fulfillment even if an after-commit callback was interrupted, and rejected fail-closed if the persisted terms are inconsistent.
- Fresh and upgrade migrations add row-local ledger constraints and abort before schema changes when legacy rows violate amount, allocation, transfer, wallet, or fulfillment invariants.
- Rails 7.2's transaction callback API is now required to prevent rolled-back ledger events.
- Ruby 3.2 and Rails 7.2.3.1 are the minimum supported runtime versions. Current security-patched Rails dependency releases cannot be installed on Ruby 3.1, and earlier Rails 7.2 patch releases contain known vulnerabilities.
- Pay 11.6.2 is now the minimum supported version. Earlier Pay releases are excluded because [GHSA-mjgf-xj26-9qf9](https://github.com/pay-rails/pay/security/advisories/GHSA-mjgf-xj26-9qf9) permits forged Paddle Billing webhooks through non-constant-time signature comparison.

### Fixed

- MySQL through Rails' Trilogy adapter is MySQL. The install and upgrade migrations now leave JSON columns without a default under it, as MySQL 8 requires, and the Pay charge fulfilment and refund lookups ask MySQL's JSON functions under it. Before, Trilogy took the SQLite paths: the migrations failed on MySQL 8, and the refund lookup compared MySQL's JSON `true` with the number `1`, which never matches, so every refund webhook saw nothing refunded before it and deducted the refunded total again, a repeated or partial refund included.

### Preserved public surface

- The established entry points remain: `credits`, `credit_history`, `give_credits`, `spend_credits_on`, `has_enough_credits_to?`, `estimate_credits_to`, `add_credits`, `deduct_credits`, callbacks, categories, scopes, and the Pay integration.
- Negative balances still floor to zero in `credits` (the wallets core can represent overdrafts, but `usage_credits` keeps its historical contract)
- `usage_credits` stays single-asset (`"credits"`) by design — multi-asset apps can use the `wallets` gem directly, side by side, including in the same app

### Tests

- The suite now contains 856 runs / 2,564 assertions, including adversarial coverage for concurrent fulfillment/refund delivery, stale processor records, processor timestamp precision, processor pauses/resumes, transfer API/error compatibility, cross-gem isolation, the `wallets` 0.4 boundary (no hold command or hold query reaches a credits wallet, and every mutation path increments `ledger_revision`), stale MySQL snapshots raced across two real connections for `spend_credits_on`, cancellation expiry and refund webhooks (on PostgreSQL and MySQL; SQLite serializes writers), the committed dummy schema against its migrations, destroy callbacks, immutable commercial terms, cancellation expiration and threshold callbacks, malformed persisted cadence, centralized cost normalization, one-time compound rounding, interrupted upgrades, and database constraints.
- Compatibility coverage includes Ruby 3.2 across both the Rails 7.2 and Rails 8.1 boundaries, Ruby 3.3/3.4/4.0 across Rails 7.2/8.1 and both the Pay 11.6.2 security floor and latest compatible Pay release, plus clean migrations and the full suite on SQLite, PostgreSQL, and MySQL. PostgreSQL and MySQL each run both the default dependency graph and the literal Ruby 3.2 / Rails 7.2 / Pay 11.6.2 minimum boundary.
- CI audits every supported dependency bundle against the latest `ruby-advisory-db` before release.
- The development Gemfile and the appraisal gemfiles pin `receipts` to `~> 2`. Every Pay 11 release raises at boot with receipts 3.0.0, so an unpinned fresh bundle could not load the test app.

### Upgrade instructions

1. Release or install `wallets` 0.4.x first; `usage_credits` 1.0 will not resolve against 0.3.x or earlier. If your app also uses `wallets` directly, run `rails generate wallets:upgrade` and migrate its own tables before deploying: `wallets` 0.4 raises on every `Wallets::Wallet` balance read until its holds table exists, and on every command until both the holds table and the `ledger_revision` column exist.
2. Update `usage_credits`, then run `rails generate usage_credits:upgrade`.
3. Review the generated migration and **back up your database** (the migration is not reversible).
4. Run the migration against a production snapshot, resolve every preflight failure, and measure its locking window before deployment. On PostgreSQL, locks acquired across all ledger DDL are held until the whole migration commits.
5. Deploy the gem update and `rails db:migrate` together — the 1.0 models expect the upgraded schema.

## [0.5.0] - 2026-03-15

- Add configurable transaction categories via `config.additional_categories` for money-like wallet use cases (marketplaces, fintech) by @rameerez in https://github.com/rameerez/usage_credits/pull/29

## [0.4.0] - 2026-01-16

- Add `balance_before` and `balance_after` to transactions by @rameerez (h/t @yshmarov) in https://github.com/rameerez/usage_credits/pull/27
- Add MySQL support and multi-database CI testing by @rameerez in https://github.com/rameerez/usage_credits/pull/28

## [0.3.0] - 2026-01-15

- Add lifecycle callbacks by @rameerez in https://github.com/rameerez/usage_credits/pull/25
- Fix credit pack fulfillment not working with Pay 10+ (Stripe data in `object` vs `data` in `Pay::Charge`) by @rameerez in https://github.com/rameerez/usage_credits/pull/26

## [0.2.1] - 2026-01-15

- Add custom `create_checkout_session` options (like `success_url`) to credit pack purchases by @yshmarov in https://github.com/rameerez/usage_credits/pull/5

## [0.2.0] - 2025-12-29

- Add Claude Code GitHub Workflow by @rameerez in https://github.com/rameerez/usage_credits/pull/14
- Add test suite by @rameerez in https://github.com/rameerez/usage_credits/pull/15
- Update Pay gem dependency to support versions 8.3 to 9.x by @rameerez in https://github.com/rameerez/usage_credits/pull/16
- Update Pay gem dependency to support version 8.3 to < 10.0 by @kaka-ruto in https://github.com/rameerez/usage_credits/pull/10
- Add Pay version matrix testing with Appraisal by @rameerez in https://github.com/rameerez/usage_credits/pull/17
- Upgrade Pay dependency to support version 10.x by @rameerez in https://github.com/rameerez/usage_credits/pull/18
- Upgrade Pay dependency to support version 11.x by @rameerez in https://github.com/rameerez/usage_credits/pull/19
- Remove payment intent metadata from Subscription checkout session by @cole-robertson in https://github.com/rameerez/usage_credits/pull/2
- Handle subscription plan changes (upgrades & downgrades) by @rameerez in https://github.com/rameerez/usage_credits/pull/20
- Add configurable minimum fulfillment period for dev/test flexibility by @rameerez in https://github.com/rameerez/usage_credits/pull/21
- Add multi-period Stripe price support for subscription plans by @rameerez in https://github.com/rameerez/usage_credits/pull/22
- Fix a bug where very fast fulfillment periods would cause credits not to expire fast enough by @rameerez in https://github.com/rameerez/usage_credits/pull/23
- Fix incomplete fulfillment update on subscription plan upgrade by @rameerez in https://github.com/rameerez/usage_credits/pull/24

## [0.1.1] - 2025-01-14

- Rename `Wallet#subscriptions` to `Wallet.credit_subscriptions` so that it doesn’t override the Pay gem’s own subscriptions association on `User`
- Add non-postgres fallbacks for PostgreSQL-only operations (namely `@>` to access json attributes)
- Add optional `expires_at` to `give_credits` so you can expire any batch of credits at any arbitrary date in the future
- Add Allocation associations to the Wallet model
- Add demo Rails app to showcase the gem features

## [0.1.0] - 2025-01-12

- Initial release

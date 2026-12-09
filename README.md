# PMP Store Credits Integration

A WordPress plugin that issues recurring store credit to **Paid Memberships Pro** members and lets them redeem it at **WooCommerce** checkout.

> **Status: v1.1 — production snapshot plus fixes.** The plugin as it ran in production, with fixes for the three defects documented below. The unmodified original is preserved at commit `fa1276a`. It is still not a polished public plugin: the remaining [known issues](#known-issues) are real. Read them before deploying.

---

## Why this exists

From the original handover — full text in [HANDOVER.md](HANDOVER.md) §2:

* **Reward recurring membership automatically.** A paying member should get immediate, tangible value on every renewal, without an administrator touching the account.
* **Control rollover and expiry.** Unused credit may carry over for a defined grace period and then expire — enough to keep members engaged and buying, not so much that the store carries indefinite liability on its balance sheet.
* **Stay lightweight.** Bridge PMPro and WooCommerce natively rather than install a heavy, expensive loyalty/points plugin that fights the site's architecture.

It was written because nothing off the shelf did this: neither PMPro nor WooCommerce could issue recurring credit tied to a billing cycle with custom rollover caps and time-based expiry; commercial credit plugins broke inside Breakdance's custom checkout templates or collided with its theme; and running WooCommerce `11.x` alongside stale add-ons produced fatal function mismatches and schema conflicts.

The rollover half of that intent is **not** in the shipped code — it resets the balance each cycle instead of carrying unused credit forward. See [known issues](#known-issues) #3.

---

## What it does

| Capability | How |
| --- | --- |
| Grant credit on joining the paid level | `pmpro_after_checkout` — compares the order's `membership_id` with the configured target level |
| Grant credit on each renewal | `pmpro_subscription_payment_completed` |
| Revoke credit when the member leaves the level | `pmpro_after_change_membership_level` + `pmpro_membership_post_membership_expiry` |
| Catch level changes made by an admin | `admin_init` sweep of `pmpro_memberships_users` rows modified in the last 5 minutes |
| Apply credit to the cart | Negative WooCommerce fee, capped at the cart subtotal, non-taxable, auto-applied once a balance exists |
| Show the balance | My Account dashboard, cart, checkout, and two shortcodes |
| Expire stale credit | Daily WP-Cron event `pmp_expire_credits` |
| Admin tooling | Manual grant to one user, bulk grant to existing members, last 50 ledger rows, plugin status panel |

## Requirements

* WordPress 5.x or newer (uses `dbDelta`, WP-Cron, shortcodes, `wp_doing_ajax`).
* PHP 7.0+ — the code uses the null-coalescing operator. 7.4 / 8.x recommended; it was not written for 8.3 deprecation-clean output.
* **Paid Memberships Pro** — needs `pmpro_getMembershipLevelForUser`, `pmpro_hasMembershipLevel`, `pmpro_after_checkout`, `pmpro_subscription_payment_completed`.
* **WooCommerce** — needs `WC()->cart->add_fee()` and HPOS-era order CRUD (`wc_get_order`).

The plugin registers its hooks only when the corresponding dependency is present, but it does *not* currently abort bootstrap when both are missing — see [known issues](#known-issues) #8.

That is the complete list. **Breakdance and SpeedyCache are not requirements.** They were the original site's stack; the notes at the end of *Install* explain what to configure if you happen to run them, and nothing else depends on them. The plugin is theme-agnostic and works with no page cache at all — any theme that renders the standard WooCommerce cart, checkout and account hooks will show the balance.

## Install

1. Copy this folder to `wp-content/plugins/pmp-store-credits-integration/`.
2. Activate **PMP Store Credits Integration** in *Plugins*.
3. The ledger table `{prefix}pmp_store_credits` is created on the next `init` (and again on activation).
4. Grant the level-1 cohort an opening balance from **Store Credits → Award Credits to Existing Members**.

### Configuration

Three private properties at the top of `PMP_Store_Credits` are the entire configuration surface:

```php
private $credit_amount          = 5;   // amount granted per cycle, in store currency (£)
private $target_membership_level = 1;  // PMPro level ID that earns credit
private $expiration_days        = 30;  // validity window of each grant
```

Change them in the file; there is no settings screen. Moving them to constants or filters is on the roadmap.

### Notes from the original deployment (not requirements)

None of the following is a dependency. They are recorded because they were the stack this plugin was built on, and each one changed its behaviour in a way that looked like a bug the first time.

* **Breakdance** — the original site used Breakdance with the Breakdance Zero Theme. Two consequences: the theme shows a blank "Breakdance not enabled" notice when the Breakdance plugin is inactive, so never disable all plugins at once while debugging; and the inline styles in `display_credit_form()` exist because Breakdance's custom checkout columns squashed the credit box. On a conventional theme neither matters.
* **A page-cache plugin** — the original site used SpeedyCache Pro on LiteSpeed. Exclude My Account, cart, checkout and `admin-ajax.php` from page cache *and* from JS/CSS minification, or the balance renders stale and the apply-credit AJAX call fails. With no page cache, nothing to do.
* **A host with tight limits** — the original ran LiteSpeed with a strict `max_execution_time`. Expiry is one unbounded query plus a per-member re-grant loop; either raise `max_execution_time` to 300 and `memory_limit` to 512M, or batch it (see roadmap).

## How it works

**Allocation.** A grant is `remove_all_credits()` followed by one insert, so a member always holds exactly one active row. `add_credits()` also cancels the previous balance, which means the "rollover" goal from the handover is *not* implemented — the current model is "reset to £5 at the start of each cycle", not "carry unused credit forward".

**Redemption.** `woocommerce_cart_calculate_fees` adds a fee named *Store Credit* with a negative amount, capped at the cart subtotal. The flag `use_store_credits` is stored in the WC session and set automatically the first time a balance is seen.

**Expiry.** The daily job expires every `active` row past `expiration_date`, then re-grants credit to members who still hold the target level. Credit therefore renews through cron as well as through PMPro payment hooks.

### Hook map

| Hook | Callback | Purpose |
| --- | --- | --- |
| `plugins_loaded` (priority 20) | `new PMP_Store_Credits()` | Bootstrap after other plugins |
| `pmpro_after_checkout` | `award_credits_after_checkout` | Grant on joining |
| `pmpro_subscription_payment_completed` | `award_credits_on_payment` | Grant on renewal |
| `pmpro_after_change_membership_level` | *two separate closures* | Revoke on leave/downgrade |
| `pmpro_membership_post_membership_expiry` | `remove_credits_on_cancellation` | Revoke on expiry |
| `admin_init` | `check_pending_level_assignments` | Reconcile admin-side level edits |
| `woocommerce_cart_calculate_fees` | `apply_credit_discount` | Apply balance as a fee |
| `woocommerce_checkout_order_processed` | `deduct_credits_on_purchase` | Mark credit used (does not fire — see #1) |
| `woocommerce_account_dashboard`, `woocommerce_before_cart_table`, `woocommerce_before_checkout_form` | display callbacks | Balance UI |
| `wp` | `schedule_credit_expiration` | Register the daily event |
| `pmp_expire_credits` | `expire_old_credits` | Expire + re-grant |
| `init` | `check_and_create_table` | Table existence check |

### Database schema

`{prefix}pmp_store_credits`

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `mediumint(9)` auto | Primary key |
| `user_id` | `bigint(20)` | Indexed |
| `credit_amount` | `decimal(10,2)` | In store currency |
| `earned_date` | `datetime` | Defaults to `CURRENT_TIMESTAMP` |
| `expiration_date` | `datetime` | Indexed |
| `status` | `varchar(20)` | `active`, `used`, `cancelled`, `expired` (indexed) |
| `source` | `varchar(50)` | `checkout`, `renewal`, `level_change`, `signup`, `admin`, `admin_change`, `auto_renewal` |

Balances are always read as `SUM(credit_amount) WHERE status='active' AND expiration_date > NOW()`, gated on `pmpro_hasMembershipLevel()` for the target level.

## Shortcodes and admin UI

| Shortcode | Output |
| --- | --- |
| `[store_credits_balance]` | Balance card for the logged-in member |
| `[store_credits_form]` | Balance + "Apply Discount" button; renders nothing at zero balance |
| `[credit_status]` | Debug line (user ID, balance, membership state) — administrators only |

**Store Credits** appears twice in wp-admin: as a submenu under *Memberships* (or *Tools* when PMPro is inactive) and as a top-level menu, both pointing at the same page. The page grants credit to a user ID, bulk-grants to existing level members, lists the last 50 ledger rows, and shows a status panel for PMPro / WooCommerce / the table.

## Verified production incident: credit expired, nothing re-granted

The log below is from a live install running this plugin (absolute paths trimmed). It is the reason issue #1 exists, and it was the highest-priority defect in the codebase.

```
[11-Aug-2025 20:21:05 UTC] [PMP CREDITS] Starting credit expiration process
[11-Aug-2025 20:21:05 UTC] [PMP CREDITS] Found 5 active members with expiring credits
[11-Aug-2025 20:21:05 UTC] [PMP CREDITS] Expired 6 credit records
[11-Aug-2025 20:21:05 UTC] Attempting to add credits - User: 2, Amount: 5, Source: auto_renewal
[11-Aug-2025 20:21:05 UTC] PHP Fatal error:  Uncaught TypeError: method_exists(): Argument #1
    ($object_or_class) must be of type object|string, null given in
    .../plugins/pmp-store-credit-auto-award.php:380
```

**What happens.** `expire_old_credits()` expires every past-due row first, then loops the affected members calling `add_credits()`. That method starts with `remove_all_credits()`, whose final block is:

```php
if (class_exists('WooCommerce') && function_exists('WC') && !is_admin()) {
    if (isset(WC()->session)) {
        WC()->session->__unset('use_store_credits');
    }
    if (method_exists(WC()->cart, 'calculate_totals')) {   // WC()->cart is null under wp-cron.php
        WC()->cart->calculate_totals();
    }
}
```

`WC()->cart` is not initialised during `wp-cron.php`, so `method_exists(null, …)` throws. The `UPDATE … SET status='expired'` has already been committed, so the member loses the credit and gets nothing back — and the fatal aborts the rest of the loop, so no later member is processed either.

**Impact.** Credit expires and is not renewed: the opposite of the intended perk, and it fails silently because PHP only logs the fatal. 159 of 160 cron runs in the sampled log found nothing to expire, so the fault stays invisible until a cycle with real expirations.

**The same block also fatals in admin context** when `WC()->session` is null — five occurrences on 12 Jul 2025, including one second before a manual grant that then never completed:

```
[12-Jul-2025 17:25:26 UTC] Attempting to add credits - User: 1, Amount: 5, Source: admin
[12-Jul-2025 17:25:26 UTC] PHP Fatal error:  Uncaught Error: Call to a member function
    __unset() on null in .../plugins/pmp-store-credit-auto-award.php:377
```

**Shape of the fix** — guard both objects before touching them, and remove the `!is_admin()` condition that hides the session clear from admin grants:

```php
if (class_exists('WooCommerce') && function_exists('WC')) {
    if (WC()->session) {
        WC()->session->__unset('use_store_credits');
    }
    if (WC()->cart && method_exists(WC()->cart, 'calculate_totals')) {
        WC()->cart->calculate_totals();
    }
}
```

**Reading line numbers.** The deployed copy is named `pmp-store-credit-auto-award.php`; this repository ships it as `pmp-store-credits-integration.php`. The live build is three lines shorter at this point, so `:377`/`:380` correspond to `:380`/`:383` here. The file has also been through several earlier builds, so older log lines can cite methods that no longer exist.

**Fixed in v1.1.** `remove_all_credits()` now checks both objects before touching them, so the cron and admin paths complete instead of dying mid-run. This section stays as the record of what happened.

## Known issues

Findings from the review of the original build. **#1 and #2 are fixed in 1.1; #3 is a product decision, not a code defect.**

| # | Severity | Issue |
| --- | --- | --- |
| 1 | **High** | **Fixed in 1.1 — the expiry cron used to fatal before it could re-grant.** `remove_all_credits()` ended with `method_exists(WC()->cart, 'calculate_totals')`, and `WC()->cart` is null under `wp-cron.php`, so `expire_old_credits()` killed the request after committing the expiry UPDATE. Members lost credit and got nothing back. See the incident section above. |
| 2 | **High** | **Fixed in 1.1 — redemption was never booked in this build.** `add_fee()` created a fee named *Store Credit* while `deduct_credits_on_purchase()` searched for *Store Credit Applied*, so the ledger stayed `active` and the same balance could be spent repeatedly. The label is now defined once (`fee_label()`), older labels are still recognised, and partial use is supported. |
| 3 | **High** | **No rollover, contrary to the handover.** `add_credits()` calls `remove_all_credits()` first (commented `non-stackable`), cancelling any unused balance: members are reset to the fixed amount each cycle instead of carrying credit forward with a cap, which is what HANDOVER §3 describes. Whether that is a bug or a deliberate "use it or lose it" rule is a product decision, not a code one. |
| 4 | Medium | `assets/credits.js` is enqueued on every front-end page but the file is not in the repository, so each page load requests a missing script. The real handler is inline in `display_credit_form()`. |
| 5 | Medium | `pmpro_after_change_membership_level` is registered twice with overlapping logic, and one handler echoes `<script>` from inside the hook instead of using `wc_enqueue_js()`. |
| 6 | Medium | `check_and_create_table()` runs `SHOW TABLES LIKE` on every `init`. Replace with a `dbDelta` version-option guard. |
| 7 | Medium | `?test_auto_credit=1` runs on `init` for *any* logged-in user and writes to `error_log`. Debug tooling should be administrator-gated or removed. |
| 8 | Medium | Bootstrap does not `return` when PMPro and WooCommerce are both absent, contrary to the guard rule in the handover. Hook registration is conditional, but class methods still call PMPro functions. |
| 9 | Low | Unprepared SQL in `SHOW TABLES LIKE '...'` and interpolated level IDs. Values are internal constants today, so not user-controllable — still not the pattern to keep. |
| 10 | Low | Escaping gaps on the admin page (`$membership->name`, raw `$_POST`-derived echoes are cast but not escaped). Administrator-only surface. |
| 11 | Low | Bulk grant prints "Credits awarded to 1 existing members" — the method returns `true`, not a count. |
| 12 | Low | Currency symbol `£`, English strings and the 30-day window are hardcoded in markup and strings; not currency-agnostic or fully i18n-ready. |
| 13 | Low | `wp_ajax_nopriv_apply_store_credit` is registered although the handler requires a logged-in user. |

## What changed in 1.1

* **`remove_all_credits()` guards `WC()->cart` and `WC()->session`.** Neither exists during `wp-cron.php` or most admin requests, and `method_exists(null, …)` is a fatal. This was killing the monthly expiry job after it had already written rows off.
* **Level changes are handled once**, by `handle_level_change()`. The previous code read the member's level *after* PMPro had written the change, so its "was on the target level" test could never pass on cancellation or downgrade — the revoke branch never ran.
* **`revoke_credits($user_id)` is public**, so it can be attached to any event that means "no longer paying" (subscription cancelled, refund) without editing the class.
* **One fee label** (`fee_label()`), used by both creation and matching, with the older labels still recognised so existing orders book correctly.
* **`deduct_credits()` consumes only what was used**, oldest expiry first, instead of marking every active row `used` regardless of amount.
* **`display_credit_form($atts = array())`** — the cart and checkout hooks call it with no arguments, which was throwing `ArgumentCountError` on those templates.
* **Bulk grant reports a real count** instead of `true`.

What 1.1 does **not** do: it does not change the reset-instead-of-rollover model, and it does not revoke at the moment a subscription is cancelled if PMPro keeps the level active until the period ends. For truly immediate revocation, either enable immediate cancellation in PMPro or call `revoke_credits()` from the gateway's cancellation hook.

## Roadmap

Aligned with the handover plan. Done in 1.1: the fatal guard, redemption booking, and the revocation handler.

1. **Decide the rollover rule** — either carry unused credit per tier up to a cap, or document "£5 per cycle, use it or lose it" and drop the rollover language from the handover.
2. Move expiry and re-grant to batched Action Scheduler jobs (50 users per tick) instead of one WP-Cron query, so a failure affects one batch rather than the whole run.
3. Split the monolith into `includes/class-pmp-credit-{allocator,rollover,expirer}.php` and `includes/class-wc-credit-integration.php`, with a guarded bootstrap file.
4. Replace hardcoded properties with constants/filters and add a settings screen.
5. Add PHPUnit / WP_Mock coverage for expiry windows, rollover caps and redemption math — the cron fatal above would have been caught by a single test that runs `expire_old_credits()` with `WC()->cart` unset.
6. Escape/i18n pass, remove debug endpoints, delete or ship `assets/credits.js`.

## Security review

Checked before this repository was published:

* No database credentials, WordPress salts, payment-gateway keys, SMTP or third-party API keys.
* No production/staging URLs, no absolute server paths, no IP addresses.
* No member emails, names, order data or exported logs.
* No `.env`, `.sql` dumps or site archives.

The scan covered both the plugin source and the handover document for key/token/password patterns, URLs, email addresses, IP addresses and filesystem paths; the only matches were the literal checklist words `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `Stripe`, `PayPal` inside the handover's pre-commit checklist, and the CSS class `striped`.

Deliberately **not** in this repository: the production `debug.log` the incident section was reconstructed from. It contains absolute server paths, the site's domain and a hosting licence key. Treat any site log the same way — it fails every item in HANDOVER §7.

Runtime caveats remain in the code itself (debug endpoint, `error_log` chatter, admin-only escaping gaps) — see [known issues](#known-issues). Report anything sensitive you spot by opening an issue rather than a pull request that quotes the value.

## Repository layout

```
pmp-store-credits-integration/
├── README.md                            # this file
├── HANDOVER.md                          # architecture, constraints, conflict history
├── .gitignore                           # WordPress plugin ignores
└── pmp-store-credits-integration.php    # the complete plugin (single file)
```

The `includes/`, `assets/` and `tests/` structure in HANDOVER.md §6 is the target for the refactor, not the current state.

## Licence

No licence is declared yet — add one before redistributing or reusing this code.

Author of the plugin header: **Nulla Labs**.

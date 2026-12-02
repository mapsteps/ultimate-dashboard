# Ultimate Dashboard (free + PRO)

Rules: `D:\MapSteps\Claude\PLUGIN-PLAYBOOK.md` (Ultimate Dashboard is a "big plugin"). What PRO relies on in free:
`PRO-DEPENDENCIES.md` (key names and storage must stay). Open work for free and PRO: `docs/TODO.md`. PRO lives in
`..\ultimate-dashboard-pro` (Bitbucket). The website (ultimatedashboard.io) has its own folder and `CLAUDE.md`:
`C:\Users\david\Desktop\Remote\ultimate-dashboard`.

## Test data on repo.local

- The owner's permanent test data stays (2 dashboard widgets, a video widget, a test admin page), and so does the
  "Summit Outdoor" screenshot showcase (items marked `_zz_test_showcase`, files in `uploads/zz-test-showcase`). While
  it's up, the owner's own items are parked with post status `zz_parked` (by `mu-plugins/zz-test-showcase.php`; their
  real status is `publish`, incl. admin page #774).
- Claude only creates or deletes its own items, prefixed "zz-test". Back up the `udb_*` options before a test and put
  them back afterwards (backups made by redirecting mysql.exe output get `\r\n` and break serialized values: strip
  char(13) and check the value unserializes).

## Docs screenshots

Never hide metaboxes or other real UI; crop instead (readers compare with their own screen). Top bar reads
"Howdy, David"; dashboard shots at a 1100px window; widgets filled with enough content.

## PRO release builds (three zips)

- ultimatedashboard.io `ultimate-dashboard-pro.zip`: master as is, unlimited (multisite on). Unlimited + Lifetime plans.
- ultimatedashboard.io `ultimate-dashboard-pro-2.zip`: master with only the multisite line (`udb_pro_ms_support` in
  `class-setup.php`) removed. Limited plans (1/5/3 sites). The site's `functions.php` picks the file per price option.
- wp-pagebuilderframework.com (bundle, product 72376): the `bundle` branch, unlimited, pointing to the PBF store.
- Release folder root keeps only: assets, helpers, modules, `class-*.php`, `ultimate-dashboard-pro.php`, `uninstall.php`.
- Before an upload, check store URL, product ID and the multisite line against the target (a wrong-store build leaves
  sites without updates: "Invalid license").
- `udb-pro-license-handover.php` (mu-plugin, same name on the UD, BAB and PBF stores) passes PRO requests with a key
  the store doesn't know to the other store and lists them under Tools > PRO Hand-over. It has domains and product IDs
  written in; update it when either changes. Advised against DRM/takedowns (GPL).

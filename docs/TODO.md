# To do: Ultimate Dashboard (free + PRO)

The one list of open work. New items go here and nowhere else; finished ones are deleted.

## Open

- Tools: export/import run as sanitize callbacks of fake options via `options.php`. Clean fix: admin-post handlers,
  but PRO removes `Tool_Module::add_settings` on multisite subsites, so change it together with PRO.

## Ideas for free (the owner picked them, Nov 12, 2026; check each isn't in PRO first)

- Maintenance mode / coming-soon screen (could reuse the login customizer look)
- Hide admin notices (tuck away plugin nags and upsells)
- Quick-links widget (grid of shortcut buttons)
- Support widget (agency logo, email, phone, "Get help" button)
- Site health widget (read-only: WP version, pending updates, last update)
- News feed widget (maybe)
- Duplicate button (copy a widget or admin page in one click)

## Decided (don't reopen)

- Parked on purpose in the 4.0 built-right pass: the onboarding completion rule, the text widget height, white label
  items, the login customizer import checks, the widget list trick, the field files, the admin page Publish+Active
  overlap.
- The small clean-up options (help tab, screen options, footer text, WP version) already exist; don't suggest them.
- The `udb_login_customizer` filter exists (generic `udb_{module_folder}` filter in `class-setup.php`).

---
name: writing-specs
description: Use when writing or changing specs in Dockspot (request, system, unit or shared examples), including choosing an example scenario, naming spec files and writing describe/context/it descriptions
---

# Writing specs

## Which kind of spec

- Never write controller specs (`type: :controller`). Use request specs, system specs, or unit specs of an extracted object.
- Request specs are named after the controller: `spec/requests/magic_sign_ups_controller_spec.rb` with `describe MagicSignUpsController do`, grouping examples under `describe "#create"` etc. (see `sessions_controller_spec.rb`). Only specs that cover several controllers (layout, auth, gating) get behaviour names.
- Layout or styling-only changes get no new specs. Don't write specs that only check which layout or header a page uses; run the existing specs for those pages and check screenshots instead.

## Choosing the scenario

- When one example stands for a general case (e.g. one form chosen to show behaviour that every form shares), pick the case most users hit: a common page on Dockspot, not a Campingspot-only or rarely used one. Don't pick the first one you find, or the one that happens to show the bug most dramatically.
- Request spec params must match what the real form submits. Read the form's view for its URL and hidden fields (e.g. the password reset form posts to the user's id, with the reset token in a hidden field), rather than building params from the route.

## Descriptions

- `describe`/`context`/`it` descriptions say what is being tested, not the incidental way the spec sets it up. If any validation error would do, write `context "when there's a validation error"`, not `context "when the boat details are invalid"`.
- Copy in assertions follows the app's terminology: "sign in", never "log in"/"login".

## Repo gotchas

- Route helpers in specs need `locale: :en`, e.g. `bookings_path(locale: :en)`.
- A signed-in guest page has two "Sign out" buttons. Use `shortcut_menu.click_button "Sign out"`.
- `record_deliveries_from(Mailer)` returns an Outbox without `empty?`, so assert `outbox.count` instead.
- Emailed links use the brand host (`test.dockspot.com`), which doesn't share the Capybara session. To follow a link in the same browser session, `visit URI(url).request_uri`.
- Request specs raise `ActionController::RoutingError` for unrouted paths (e.g. behind a route constraint), so use `expect { get(...) }.to raise_error(ActionController::RoutingError)`.
- A typo'd matcher on `page` (e.g. an undefined `have_heading`) hangs rspec forever, because super_diff tries to inspect the whole Capybara session.

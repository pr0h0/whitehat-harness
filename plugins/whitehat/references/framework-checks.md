# Framework-Specific Checks

Apply only the sections matching the stack found in the scope phase (Gemfile,
package.json, composer.json, requirements). Paste the matching section into
the prompt of the agent that owns that surface. Each item is a place where the
framework's default differs from what the code appears to promise — confirm in
the installed version's source when the answer decides a finding.

## Any framework — admin / staff panels
- Build a **role matrix**: every action (index, show, create, update, destroy,
  every custom/member/collection/batch action, every export) × every role.
  For each cell, cite the line where the check actually runs. A cell with no
  line is a candidate finding.
- A permission predicate that controls whether a button or menu item is
  *shown* is not a check on the request. Submit the action directly.
- Overridden or hand-written actions skip whatever the generated action did
  (authorization, scoping, strong parameters). Diff each one against the
  default.
- Fields that drive a privileged job (deletion dates, flags read by a
  scheduler) are a second way to perform that job — check who can edit them.
- Exports: compare the column allowlist with the list of fields the role may
  see; check filters/sorts on fields the role may not see; neutralise
  spreadsheet formulas (`= + - @` prefixes) in user-controlled cells.
- Panels embedded in a permitted page (activity logs, related records) must
  check the permission for the *embedded* record type.

## ActiveAdmin (Ruby)
- Authorization runs only inside `collection`, `resource` and
  `build_resource`. A `controller do … def create/update` that builds the
  record itself (`Model.new`, `Model.create`) never calls the policy — it
  needs an explicit `authorize!`.
- `collection_action` and `member_action` have no implicit authorization.
- `batch_action … if:` only hides the menu entry; the dispatcher runs any
  submitted batch action. The block itself must authorize.
- With Pundit, the policy is looked up by the **registered model class**. If
  the resource is registered on a different class than the policy was written
  for, lookup falls back to the default policy — find which class each
  `register` uses and which policy file actually loads.
- `permit_params` on security-relevant columns (role, flags, dates read by
  jobs) and ransack `ransackable_attributes`/`ransackable_associations`.
- CSV builders: decrypted/encrypted attributes, PII lists, formula cells.

## Rails
- Middleware that matches `req.path == "/x"` (Rack::Attack throttles,
  allowlists) does not match `/x.html`, `/x.json`, `/x/` or a mounted
  prefix, but the router serves the same action. List the route's accepted
  variants (`(.:format)`, trailing slash) and test each against the matcher.
- `config.filter_parameters` matches by substring of the parameter **name**.
  Collect the real names of secret-bearing params (MFA `code`, `otp`, reset
  tokens, API keys in forms) and check each is covered.
- A `before_action` guard that neither renders nor redirects does not stop
  the action. Read every guard to its last line; "records a lock" is not
  "blocks the request".
- `skip_before_action` / `only:` / `except:` lists on auth callbacks; actions
  added later that the list no longer covers.
- Signed vs encrypted cookies: what each holds, expiry enforced server-side,
  and what binds it to one account and one challenge.
- `params.to_unsafe_h`, `permit!`, and array/hash params where the code
  assumes a scalar (`ids: ["1,2,3"]`, nested arrays).
- Cache keys (`Rails.cache`) missing the tenant; `find_by` on a global key
  without a tenant scope.

## Laravel / Symfony (PHP)
- Policies and gates not invoked in custom controller methods or Nova/Filament
  actions; `authorizeResource` covering only the standard seven actions.
- Route model binding without tenant scoping; `$guarded = []`.
- Throttle middleware keyed on route name vs. alternative URIs for the same
  controller.

## Express / Next.js / Remix (Node)
- Middleware order: auth registered after the route, or a router mounted
  outside the protected prefix; case/trailing-slash/encoded-path variants.
- Next.js: route handlers and server actions are public endpoints regardless
  of which page renders the form; middleware `matcher` gaps.
- Remix: `loader`/`action` each need their own auth; resource routes.

## Django / FastAPI (Python)
- DRF `permission_classes` missing on `@action` methods; `get_queryset` not
  tenant-scoped; admin `actions` and `get_readonly_fields` per role.
- FastAPI dependencies declared on the router but not on later-added routes.

# CRM whitelisted API inventory

Ticket: frappe/crm#4088, part of the map frappe/crm#4087. Read-only research.

Source: `origin/develop` at `a2b7243f7` (2026-12-14). Release status is read from `origin/version-15` and `origin/version-16`. Other apps are read from `origin/develop` of helpdesk, telephony, whatsapp, erpnext, frappe and insights in the stack bench.

The same rows are in `research/crm-api-inventory.csv`. The scripts are not in the repo.

## Summary

The scan found **218** whitelisted methods. This matches the 218 in the ticket. 157 are released (129 on both branches, 28 on version-16 only). 61 exist only on develop.

### Verdicts

| Verdict | All | Released | Develop-only |
|---|---|---|---|
| keep | 81 | 39 | 42 |
| fix in place | 36 | 32 | 4 |
| merge | 23 | 21 | 2 |
| use generic API | 5 | 5 | 0 |
| keep UI-shaped | 49 | 37 | 12 |
| remove | 17 | 16 | 1 |
| remove? | 7 | 7 | 0 |
| **Total** | **218** | **157** | **61** |

What the verdicts mean here:

- **keep**: a user task, and it follows the rules or needs only a small fix noted in the row.
- **fix in place**: the task is right. The method breaks a convention that a change in place can fix (POST, types, docstring, return shape).
- **merge**: the same task is served by another method, or two methods are one task. The target is in the row.
- **use generic API**: `crm.api.record` or `frappe.client` gives the same result.
- **keep UI-shaped**: rendering data, a webhook, a link target or a desk button. The agent is not offered it.
- **remove**: no task and no caller, or only a deprecated wrapper whose last caller moves first (the row says which). Dynamic paths were checked. A released method keeps a deprecation wrapper for one major release first (ruling 2).
- **remove?**: no caller found, but a reason to ask first. The reason is in the row.

### Areas

| Area | Methods | keep | fix | merge | generic | UI-shaped | remove | remove? |
|---|---|---|---|---|---|---|---|---|
| lists and views | 28 | 7 | 2 | 7 | 0 | 5 | 7 | 0 |
| record | 20 | 12 | 1 | 0 | 0 | 1 | 6 | 0 |
| telephony | 19 | 14 | 0 | 3 | 0 | 2 | 0 | 0 |
| home | 18 | 5 | 1 | 3 | 0 | 8 | 0 | 1 |
| erpnext | 13 | 3 | 1 | 3 | 0 | 5 | 0 | 1 |
| record page | 12 | 12 | 0 | 0 | 0 | 0 | 0 | 0 |
| forms | 10 | 0 | 2 | 2 | 1 | 5 | 0 | 0 |
| users and invitations | 9 | 0 | 6 | 0 | 1 | 2 | 0 | 0 |
| booking | 9 | 6 | 0 | 1 | 0 | 2 | 0 | 0 |
| dashboard | 9 | 0 | 2 | 0 | 0 | 7 | 0 | 0 |
| lead and deal | 8 | 0 | 7 | 0 | 0 | 0 | 0 | 1 |
| settings | 7 | 0 | 3 | 0 | 1 | 3 | 0 | 0 |
| search and palette | 7 | 2 | 0 | 0 | 0 | 5 | 0 | 0 |
| email | 6 | 3 | 3 | 0 | 0 | 0 | 0 | 0 |
| contact and organization | 5 | 0 | 2 | 0 | 2 | 0 | 1 | 0 |
| demo | 5 | 2 | 0 | 1 | 0 | 1 | 0 | 1 |
| onboarding | 5 | 2 | 0 | 0 | 0 | 1 | 2 | 0 |
| enrichment | 5 | 3 | 2 | 0 | 0 | 0 | 0 | 0 |
| calendar | 4 | 1 | 3 | 0 | 0 | 0 | 0 | 0 |
| sidebar | 4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| lead syncing | 4 | 0 | 0 | 0 | 0 | 2 | 1 | 1 |
| activities | 3 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| integrations | 3 | 1 | 0 | 2 | 0 | 0 | 0 | 0 |
| notifications | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| session and auth | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 2 |

### Conventions failed

Desk-button doc methods (10) are not counted against the rules. Counts below are over the other 208.

| Rule | Methods failing |
|---|---|
| Not covered by an `AgentApiRules` class | 152 |
| No `methods=` (all HTTP verbs allowed) | 113 |
| No return type | 95 |
| Read without `@frappe.read_only` | 93 |
| No docstring | 80 |
| Docstring lacks `name:` lines | 66 |
| No test that names the method | 47 |
| JSON-text or Document argument type | 17 |
| Pass every check | 23 |

Only 10 modules have an `AgentApiRules` class: `record`, `page_layout`, `command_palette`, `scripts`, `notifications`, `list_view`, `crm.integrations.api`, `crm_call_log`, `crm_fields_layout` and `fcrm_note`. They hold 56 methods. The `read_only` and test checks are heuristics: the test check looks for the method name in a test file that also names its module.

## Top findings

1. **Most of the surface is outside the rules.** 56 of 218 methods sit in a covered module. 113 of the 208 non-desk methods set no `methods=`, 80 have no docstring, and only 19 methods use `read_only`.
2. **Twelve deprecated wrappers in `crm/api/doc.py` can go.** Only `doc.get_data` still has a live caller: `ViewControls.vue:613` (the export). Move that call, and the twelve have no caller. `doc.get_fields` is not a wrapper and still has two UI callers. All twelve are released, so each keeps a wrapper for one release.
3. **Twin methods.** `activities.get_activities` and `record.get_activities`. `views.get_views` and `list_view.get_views` (the UI calls the old one). `contact.get_linked_deals` and `record.get_connections`. `whatsapp.is_whatsapp_enabled` and `is_whatsapp_installed`. `exotel.is_integration_enabled`, `twilio.is_enabled` and `is_call_integration_enabled`. `get_contact_lead_or_deal_from_number` and `get_contact_by_phone_number`. `can_view_quotations` and `can_create_quotations`.
4. **The skills still teach old paths.** `skills/frappe-crm/SKILL.md` names `crm.api.activities.get_activities` and the `crm_deal` contact methods. `skills/crm-email` names `crm.api.email.find_templates` and `render_template`. A move needs a skill edit and a wrapper, or the agent breaks.
5. **CRM View Settings has 8 whitelisted methods** (`create`, `update`, `delete`, `public`, `pin`, `set_as_default`, `create_or_update_standard_view`, `fetch_and_update_kanban_columns`). They take a whole view dict with JSON-string fields, and most have no docstring. `ViewControls.vue` chains them with two reloads. One typed `save_view` plus `delete_view` and `set_default_view` serves the same tasks.
6. **31 methods have no UI, page-script, www or other-app caller.** They are called only from tests, docs, skills or Python inside CRM. 28 are released. The map's quick grep listed 35 candidates and named `booking.*` as a false one. This scan confirms that: the five public booking methods are live through `crm/templates/includes/crm_book.js`. The list is in "Methods with no caller" below.
7. **Paths that must not move without a wrapper because outsiders hold them:** the Twilio and Exotel webhook URLs (saved in the provider console by CRM Twilio Settings and shown to the user for Exotel), `accept_invitation` (inside sent emails), `trial_feedback.receive_trial_feedback` (Frappe's billing code calls it on another site), `return_to_connector` (the MCP gateway), `live_demo.login`, and the booking guest methods. Site page scripts can also call any path through `page.call`, which no scan can see.
8. **Other apps hardly depend on CRM.** Helpdesk, Telephony, ERPNext and Insights make no calls to CRM paths. Telephony and Helpdesk mirror two names (`is_call_integration_enabled`, `get_contact_by_phone_number`) in their own namespace. Frappe calls only `receive_trial_feedback`. WhatsApp names `crm.api.whatsapp.validate_access` as a hook path, which is not whitelisted but moves with the module. Frappe's `ui/` docs name `crm.api.doc.*` in comments only.
9. **Reads that are not reads.** `dashboard.get_dashboard` creates the default dashboard and commits inside a read. `erpnext.check_customer_for_quotation` creates a customer under a read-looking name. `dashboard.get_chart` and `settings.create_email_account` return errors as values and not as exceptions.
10. **Unbounded or heavy reads.** `session.get_organizations` returns every field of every organization. `session.get_users(include_all)` returns every enabled user with roles as a pair of lists. `crm_deal.get_deal_contacts` loads one document per contact. `doc.get_fields` returns whole DocField docs. `booking.list_pages` has no limit.

## Missing task APIs

UI actions that chain calls on the frontend, because no task method exists. Ranked by how much the agent loses.

| # | Task | What the UI does today | Proposed method |
|---|---|---|---|
| 1 | Set who is assigned to a record | `AssignmentModal.vue` computes a diff, calls `record.remove_assignees`, then `frappe.desk.form.assign_to.add` (or `add_multiple` for bulk). `recordPeople.js` assigns and unassigns with two other calls. | `record.set_assignees(doctype, names, assignees)` |
| 2 | Share a record with people and set the level | `recordPeople.js` sends one `frappe.share.add` per user in parallel. A level change runs 1 to 3 `frappe.share.set_permission` calls one after another. | `record.share_record` and `record.set_share_level` |
| 3 | Add a new contact to a deal | `dealContacts.js` opens the Contact form, inserts it with `frappe.client.insert`, then calls `crm_deal.add_contact`. | `add_contact(deal, contact or new values)` |
| 4 | Remove a hierarchy node (reassign or cascade) | `useRemoveNode.js` loops `frappe.client.set_value` over the children, or `frappe.client.delete` over all descendants, one call each. | `hierarchy.remove_node(name, mode)` |
| 5 | Open a list | The list screen calls `get_list_view` plus up to six metadata methods (`get_sort_fields`, `get_filter_fields`, `get_group_by_fields`, `get_quick_filters`, `get_views`, `get_list_scripts`). | `list_view.get_list_controls(doctype)` |
| 6 | Save, pin, share, default or delete a view | `ViewControls.vue` calls one of eight `crm_view_settings` methods, then reloads the views store and the list. | `list_view.save_view`, `delete_view`, `set_default_view` |
| 7 | Last activity of a record (or of many) | The agent reads the whole timeline with `record.get_activities` to find the last item. This is a gap from the 2026-12-01 experiments. | `record.get_last_activity(doctype, names)` |
| 8 | Send an email from a record | `CommunicationArea.vue` calls `get_unsubscribed_emails`, then Frappe's `communication.email.make` with about 14 arguments. Recipients are comma strings and `send_email=1` is a trap. | `email.send_email(doctype, name, to, cc, bcc, subject, content, send_after)` |
| 9 | Add a follow-up task | `followUp.js` builds the task defaults in the browser and inserts a CRM Task with `frappe.client.insert`. Completing it is another `set_value`. | `task.add_follow_up(doctype, name, title, due_date)` (check the defaults first) |
| 10 | Import leads from a file | `leadImport.js` inserts a Data Import, saves the mapping with `set_value`, reads a preview, starts the import and polls. Frappe's methods only. | `lead.import_leads` (low priority, a wizard) |
| 11 | Connect an email account in setup | `SetupEmail.vue` calls `create_email_account`, then `frappe.client.set_value` on the setup state. | Fold the second call into `create_email_account` (minor) |

## Methods with no caller

No UI, page-script, www, doctype-js, hook or other-app caller was found. Tests, docs, skills and plain Python calls inside CRM are not counted as callers. The list comes from the script after dynamic-path checks (`call('...')`, template strings with `${API}.name`, `frm.call`, `method: 'name'`, www `api('name')`).

| Method | Released | Why no caller counts | Verdict |
|---|---|---|---|
| `api.get_translations` | v15+v16 | none | remove? |
| `api.activities.get_activities` | v15+v16 | none in UI (UI uses record.get_activities); docs/skills name it; a patch string names it; tests | merge into crm.api.record.get_activities |
| `api.auth.oauth_providers` | v15+v16 | none | remove? |
| `api.booking.hosts_without_google` | develop-only | tests-only | merge into booking.google_status |
| `api.contact.get_linked_deals` | v15+v16 | tests-only | remove |
| `api.doc.sort_options` | v15+v16 | tests-only | remove |
| `api.doc.get_filterable_fields` | v15+v16 | tests-only (comments in frappe/ui name it) | remove |
| `api.doc.get_group_by_fields` | v15+v16 | tests-only | remove |
| `api.doc.get_quick_filters` | v15+v16 | tests-only | remove |
| `api.doc.update_quick_filters` | v15+v16 | tests-only | remove |
| `api.doc.get_assigned_users` | v15+v16 | tests-only | remove |
| `api.doc.remove_assignments` | v15+v16 | tests-only | remove |
| `api.doc.add_seen` | v15+v16 | tests-only | remove |
| `api.doc.get_linked_docs_of_document` | v15+v16 | tests-only | remove |
| `api.doc.remove_linked_doc_reference` | v15+v16 | tests-only | remove |
| `api.doc.delete_bulk_docs` | v15+v16 | tests-only | remove |
| `api.exchange_rate.get_exchange_rate` | v15+v16 | python(2); python only | remove? |
| `api.home.get_counts` | v16 only | tests only | remove? |
| `api.list_view.get_column_fields` | develop-only | python(1); python only | remove |
| `api.list_view.get_views` | develop-only | tests-only (the UI calls crm.api.views.get_views) | merge with crm.api.views.get_views |
| `api.onboarding.get_first_lead` | v15+v16 | tests only | remove |
| `api.onboarding.get_first_deal` | v15+v16 | tests only | remove |
| `demo.api.get_demo_state` | v15+v16 | none | remove? |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.get_open_sync_issues` | v15+v16 | python only | merge into get_product_sync_status |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.dismiss_sync_issue` | v15+v16 | none found | remove? |
| `fcrm.doctype.fcrm_note.fcrm_note.set_pinned` | v15+v16 | tests and docs only | keep |
| `integrations.api.get_contact_lead_or_deal_from_number` | v15+v16 | tests only | merge into get_contact_by_phone_number |
| `integrations.exotel.handler.is_integration_enabled` | v15+v16 | python only | merge into integrations.api.is_call_integration_enabled |
| `integrations.twilio.api.is_enabled` | v15+v16 | python(1); python only | merge into integrations.api.is_call_integration_enabled |
| `lead_syncing.doctype.lead_sync_source.facebook.fetch_and_store_pages_from_facebook` | v15+v16 | python(1); python only | remove? |
| `lead_syncing.doctype.lead_sync_source.facebook.get_pages_with_forms` | v15+v16 | none | remove |

That is 31 methods. Webhooks and link targets with an outside caller (Twilio, Exotel, MCP gateway, demo site, invite email) are not in this list.

## Unsure and to check

- `get_translations` and `oauth_providers` are guest endpoints. No caller was found, but an outside client may call them. Hence `remove?`.
- `get_exchange_rate`: deal and organization use it as plain Python. Dropping the whitelist is a one-way door for a released method.
- `dismiss_sync_issue` has no caller. It may belong to a settings button not built yet. Ask whoever owns the ERPNext sync.
- `get_demo_state` has no caller. The SPA reads `window.demo_data_created` from boot.
- `set_pinned` has no UI caller, only tests and the agent contract. It is kept as an agent task. Confirm the UI pins notes some other way.
- Site page scripts saved by users can call any path with `page.call`. No scan sees them. Every released method needs its wrapper, even the UI-only ones.
- The Twilio webhook URLs are written to the Twilio console by CRM Twilio Settings. Exotel gives the user a URL to paste. Do not move `crm.integrations.*` paths without redirects.
- The conventions column uses heuristics for three rules: read_only (any read without the decorator), tests (the method name appears in a test file that names its module), and JSON-text types (a `str` mixed with `list` or `dict`). Bounded output and real key names were judged by reading, and only the clear cases are flagged.
- Verdicts for `home.*` (18 methods, v16-only) and `forms.*` are proposals. The wrappers there are one-line calls into classes that were not read in full.

## Full table

Columns: path (without `crm.`), HTTP, callers, user task, release, conventions failed, verdict and reason. Path file and line are in the CSV. A row's *kind* is in the CSV too (read, write, render, webhook, link, desk, dev).

### activities (3)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.activities.get_activities` | any (no methods=) | none in UI (UI uses record.get_activities); docs/skills name it; a patch string names it; tests | activities: read the timeline of a lead or deal | v15+v16 | first docstring line too long; docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules | merge into crm.api.record.get_activities | Same task as record.get_activities. The UI already uses the record API. The skills still name this path, so update them and keep a wrapper (released). |
| `api.comment.add_comment` | any (no methods=) | UI(2); docs/skills | activities: add a comment with attachments | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; docstring style is :param; returns full doc; docstring has no 'name:' lines | fix in place | Keep (adds mentions and attachments). Make it POST, add arg docstring lines, return typed keys, not the whole Comment doc. |
| `fcrm.doctype.fcrm_note.fcrm_note.set_pinned` | POST | tests and docs only | notes: pin or unpin a note | v15+v16 | none | keep | A real task (keeps a history entry). No UI caller found, so it serves the agent and API users. |

### booking (9)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.booking.book` | POST, guest | www(1); www: crm_book.js; docs/skills | booking: a visitor books a slot | develop-only | docstring lacks argument lines; types: values (JSON text or Document type); not in AgentApiRules; guest | keep | Public booking contract. Fix the values type (dict / str / None is JSON text). |
| `api.booking.cancel_booking` | POST, guest | www(1); www: crm_book.js | booking: a visitor cancels | develop-only | no docstring; not in AgentApiRules; guest | keep | Public booking contract. |
| `api.booking.create_page` | any (no methods=) | UI(1) | booking: create a page with defaults | develop-only | docstring lacks argument lines; no methods=; not in AgentApiRules; no test found | keep | Atomic create with defaults (hours, host, timezone). Make it POST. |
| `api.booking.get_booking` | GET, guest | www(1); www: crm_book.js | booking: look up a booking by token | develop-only | no docstring; no read_only; not in AgentApiRules; guest | keep | Public booking contract. |
| `api.booking.get_slots` | GET, guest | www(1); www: crm_book.js | booking: free slots of a public page | develop-only | docstring lacks argument lines; no read_only; not in AgentApiRules; guest | keep | Public booking page contract. Guest and rate limited. Not offered to the agent. |
| `api.booking.google_status` | any (no methods=) | UI(1) | booking: Google Calendar status for the editor | develop-only | first docstring line too long; docstring lacks argument lines; no methods=; no read_only; types: users (JSON text or Document type); not in AgentApiRules | keep UI-shaped | Editor rendering data. Add GET and read_only. |
| `api.booking.hosts_without_google` | any (no methods=) | tests-only | booking: hosts without Google Calendar | develop-only | docstring lacks argument lines; no methods=; no read_only; types: users (JSON text or Document type); not in AgentApiRules | merge into booking.google_status | Only google_status calls it. Make it a plain function. Develop-only, so it can go outright. |
| `api.booking.list_pages` | any (no methods=) | UI(1) | booking: list pages with hosts and booking counts | develop-only | no docstring; no methods=; no read_only; not in AgentApiRules; unbounded | keep UI-shaped | List screen data (joins hosts and counts). Add docstring and GET. |
| `api.booking.reschedule_booking` | POST, guest | www(1); www: crm_book.js | booking: a visitor reschedules | develop-only | no docstring; not in AgentApiRules; guest | keep | Public booking contract. |

### calendar (4)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.event.delete_event` | POST | UI(2) | calendar: delete an event (owner rule) | develop-only | docstring lacks argument lines; no return type; not in AgentApiRules | keep | Follows POST. Add AgentApiRules. |
| `api.event.get_calendar_people` | any (no methods=) | UI(1) | calendar: whose calendars I can open | develop-only | first docstring line too long; no methods=; no read_only; not in AgentApiRules | fix in place | Add GET and read_only. |
| `api.event.get_event` | any (no methods=) | UI(2) | calendar: open one event | develop-only | docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules | fix in place | Add GET and read_only. |
| `api.event.get_event_list` | any (no methods=) | UI(1) | calendar: list events the user may see | develop-only | no docstring; no methods=; no read_only; types: fields, filters, or_filters (JSON text or Document type); not in AgentApiRules | fix in place | Keep (visibility rule). Add docstring, GET, and real types (fields, filters are JSON text). Remove **kwargs. |

### contact and organization (5)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.contact.create_new` | any (no methods=) | UI(2) | contact: add an email or phone to a contact | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; no test found; field is a free string; returns True | fix in place | Keep the task. Rename (create_new says nothing), use Literal for field, return the new row, make it POST. |
| `api.contact.get_linked_deals` | any (no methods=) | tests-only | contact: deals that list a contact | v15+v16 | first docstring line too long; docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; unbounded | remove | No caller. The UI call went away in #3783. record.get_connections covers it. Released, so keep a wrapper for one release. |
| `api.contact.search_emails` | any (no methods=) | UI(3) | email: find contacts with an email for the composer | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found; rows are lists not dicts | use generic API | frappe.client.get_list on Contact with an email filter does the same. Returns bare lists, not real field names. |
| `api.contact.set_as_primary` | any (no methods=) | UI(2) | contact: make an email or phone primary | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; no test found; free string field; returns True | fix in place | Keep the task. Make it POST, Literal field, return the contact's rows. |
| `api.session.get_organizations` | any (no methods=) | UI(1) | organizations: list all organizations | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found; unbounded | use generic API | frappe.client.get_list on CRM Organization. It returns every field of every organization (fields=*, no limit), which is too big on large sites. |

### dashboard (9)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.dashboard.customize_insights_dashboard` | any (no methods=) | UI(1) | dashboard: copy a shipped Insights dashboard | v16 only | first docstring line too long; docstring lacks argument lines; no methods=; not in AgentApiRules; no test found | keep UI-shaped | Settings screen action. Make it POST. |
| `api.dashboard.get_chart` | any (no methods=), read_only | UI(1) | dashboard: numbers of one chart | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; error returned as a key | fix in place | A real task. Raise on a bad name, not {'error': ...}. Add GET and a return type. |
| `api.dashboard.get_chart_options` | any (no methods=), read_only | UI(1) | dashboard: options of the Add chart dialog | develop-only | no methods=; no return type; not in AgentApiRules | keep UI-shaped | Rendering data for a dialog. Add GET. |
| `api.dashboard.get_dashboard` | any (no methods=) | UI(1) | dashboard: layout with data for every widget | v15+v16 | docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; write in a read | keep UI-shaped | Rendering. It also creates the default dashboard and commits during a read. Not read_only, no return type. Dispatches by widget name. |
| `api.dashboard.get_insights_dashboards` | any (no methods=) | UI(1) | dashboard: list Insights dashboards I can open | v16 only | no methods=; no read_only; not in AgentApiRules; no test found | keep UI-shaped | Rendering data for the picker. Add GET and read_only. |
| `api.dashboard.pick_insights_dashboard` | any (no methods=) | UI(1) | dashboard: remember my last dashboard | v16 only | docstring lacks argument lines; no methods=; not in AgentApiRules; no test found | keep UI-shaped | A user default. Make it POST. |
| `api.dashboard.reset_insights_dashboard` | any (no methods=) | UI(1) | dashboard: show the shipped dashboard again | v16 only | first docstring line too long; docstring lacks argument lines; no methods=; not in AgentApiRules; no test found | keep UI-shaped | Settings screen action. Make it POST. |
| `api.dashboard.reset_to_default` | any (no methods=) | UI(1) | dashboard: reset the manager dashboard | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; no test found | fix in place | Keep (admin task). Make it POST, add docstring and return type. |
| `api.digest.has_outgoing_email_account` | any (no methods=) | UI(1) | digest: is an outgoing email account set up | v16 only | first docstring line too long; no methods=; no read_only; not in AgentApiRules | keep UI-shaped | Settings screen check. Add GET and read_only. |

### demo (5)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.live_demo.login` | GET, guest | external: demo site link; docs/skills | demo: sign in the live demo user | v15+v16 | no docstring; no return type; not in AgentApiRules; no test found; guest | keep | Public demo site only (guest, rate limited). Not a task for users or agents. |
| `demo.api.clear_demo_data` | any (no methods=) | UI(1) | demo: clear the demo data | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules | merge into demo.discard_demo_data | Two buttons for one effect; discard also blocks re-creation. One method with a keep_discarded flag. |
| `demo.api.discard_demo_data` | POST | UI(1) | demo: discard the demo data for good | v16 only | first docstring line too long; no return type; not in AgentApiRules; no test found | keep | A real task. Add a return type. |
| `demo.api.get_demo_state` | any (no methods=) | none | demo: has demo data been created | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found | remove? | No caller. The SPA reads window.demo_data_created from boot. Released, so needs a wrapper first. |
| `fcrm.doctype.fcrm_settings.fcrm_settings.FCRMSettings.restore_demo_data` | any (no methods=) | doctype-js(1); doctype-js: fcrm_settings.js | settings: restore demo data | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for a desk button. |

### email (6)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.email.cancel_scheduled_email` | any (no methods=) | UI(2) | email: cancel a scheduled email and get the draft | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules | fix in place | Keep (atomic). Make it POST and add a return type. |
| `api.email.find_templates` | any (no methods=), read_only | skill crm-email; docs/skills | email: find templates by keywords | develop-only | first docstring line too long; docstring lacks argument lines; no methods=; not in AgentApiRules | keep | Follows the rules and the email skill uses it. Add AgentApiRules. |
| `api.email.render_template` | any (no methods=), read_only | skill crm-email; docs/skills | email: render a template for a record | develop-only | docstring lacks argument lines; no methods=; not in AgentApiRules | keep | Same as find_templates. |
| `api.email.send_scheduled_email_now` | any (no methods=) | UI(2) | email: send a scheduled email now | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules | fix in place | Keep. Make it POST and add a return type. |
| `api.get_unsubscribed_emails` | GET/POST, read_only | UI(2) | email: drop recipients who opted out | v15+v16 | not in AgentApiRules | keep | Follows the rules. Only the AgentApiRules class is missing. |
| `api.get_user_signature` | any (no methods=), read_only | UI(2); docs/skills | email: get my signature for the composer | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules | fix in place | Used by the composer. Needs methods=['GET'], docstring and a return type. |

### enrichment (5)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `domain_enrichment.api.enrich` | any (no methods=) | UI(1); doctype-js(1); python(1); docs/skills | enrichment: enrich a record from its website | v15+v16 | docstring lacks argument lines; no methods=; not in AgentApiRules; docstring has no 'name:' lines | keep | A real task. Docstring uses prose, not 'name:' lines. |
| `domain_enrichment.api.get_enriched_fields` | any (no methods=) | UI(2) | enrichment: which fields were enriched | v15+v16 | docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules; docstring has no 'name:' lines | fix in place | Add GET and read_only. Docstring style. |
| `domain_enrichment.api.get_status` | any (no methods=) | UI(1) | enrichment: status of the running job | v15+v16 | docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules; docstring has no 'name:' lines | fix in place | Add GET and read_only. Docstring style. |
| `domain_enrichment.api.retry` | any (no methods=) | doctype-js(1); python(1); doctype-js: desk button (UI bare); docs/skills | enrichment: re-run a past enrichment | v15+v16 | docstring lacks argument lines; no methods=; not in AgentApiRules; docstring has no 'name:' lines | keep | Used by a desk button on the run record. Make it POST. |
| `domain_enrichment.api.undo` | POST | UI(1) | enrichment: undo the last enrichment | v15+v16 | docstring lacks argument lines; not in AgentApiRules; docstring has no 'name:' lines | keep | Follows POST. Docstring style. |

### erpnext (13)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.ERPNextCRMSettings.get_external_companies` | any (no methods=) | UI(1) | erpnext: list companies of the other site | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for the settings page. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.ERPNextCRMSettings.is_erpnext_installed` | any (no methods=) | UI(1) | erpnext: is ERPNext installed | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for the settings page. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.ERPNextCRMSettings.run_product_sync` | any (no methods=) | UI(1) | erpnext: start the product sync | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for the settings page. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.can_create_quotations` | any (no methods=) | UI; page-script; page-script test fixtures | erpnext: can I create quotations | v15+v16 | first docstring line too long; no methods=; no read_only; no return type; not in AgentApiRules; no test found | merge into one quotation access method | Same as can_view_quotations. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.can_view_quotations` | any (no methods=) | UI(1) | erpnext: can I see quotations | v15+v16 | no methods=; no read_only; no return type; not in AgentApiRules; no test found | merge into one quotation access method | Two permission flags the SPA asks one after the other. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.check_customer_for_quotation` | any (no methods=) | doctype-js: crm/public/js/erpnext_sales_order_customer.js (injected into the ERPNext Sales Order form); page-script | erpnext: make the customer for a quotation | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; no test found | fix in place | It creates a customer on a read-looking name. Make it POST and add return type. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.dismiss_sync_issue` | any (no methods=) | none found | erpnext: dismiss a sync issue | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; no test found | remove? | No caller (no UI call to dismiss). May be a button not built yet. Ask the ERPNext owner. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.get_customer_link` | any (no methods=) | page-script(1); page-script: crm_deal/record.js | erpnext: link to the deal's customer | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found | keep | Used by the shipped page script. Add docstring, GET, read_only. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.get_deal_quotations` | any (no methods=) | UI(1) | erpnext: quotations of a deal | v15+v16 | docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; no test found | keep | A real task. Add GET, read_only, return type. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.get_open_sync_issues` | any (no methods=) | python only | erpnext: open sync issues | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found | merge into get_product_sync_status | Only get_product_sync_status calls it. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.get_product_sync_status` | any (no methods=) | UI(1) | erpnext: product sync status for settings | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found | keep UI-shaped | Settings rendering data. Add GET and read_only. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.get_quotation_url` | any (no methods=) | page-script(1) | erpnext: URL to start a quotation | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | keep UI-shaped | Builds a URL for the UI button. Add docstring. |
| `fcrm.doctype.erpnext_crm_settings.erpnext_crm_settings.prefill_quotation_items` | any (no methods=) | doctype-js: crm/public/js/erpnext_quotation_prefill.js (injected into the ERPNext Quotation form); page-script | erpnext: product rows for a quotation | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | keep | Used by the shipped page script. Add docstring, GET, read_only. |

### forms (10)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.form.delete_form` | any (no methods=) | UI(1) | forms: delete a form | v15+v16 | no docstring; no methods=; not in AgentApiRules; no test found | fix in place | Keep (manager check, booking forms). Make it POST and add a docstring. |
| `api.form.get_form_config` | any (no methods=) | UI(1) | forms: one form's config | v15+v16 | docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules | keep UI-shaped | Builder data. |
| `api.form.get_form_fields` | any (no methods=) | UI(1) | forms: fields a form can map to | v15+v16 | docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules; no test found | keep UI-shaped | Form builder data. |
| `api.form.get_hidden_seed` | any (no methods=) | UI(1) | forms: hidden seed fields | v15+v16 | docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules; no test found | keep UI-shaped | Form builder data. |
| `api.form.grant_guest_link_access` | any (no methods=) | UI(1) | forms: let guests pick a link target | v15+v16 | first docstring line too long; docstring lacks argument lines; no methods=; not in AgentApiRules; no test found | keep UI-shaped | Builder action (writes a Custom DocPerm). Make it POST. |
| `api.form.link_field_guest_access` | any (no methods=) | UI(1) | forms: can guests pick this link target | v15+v16 | docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules; no test found | merge into forms.get_form_config | Builder notice data. Fold it into the config response. |
| `api.form.list_forms` | any (no methods=) | UI(1) | forms: list forms | v15+v16 | no methods=; no read_only; not in AgentApiRules; no test found | use generic API | frappe.client.get_list on Web Form with a filter does the same. It also hides booking forms. |
| `api.form.save_form` | any (no methods=) | UI(2) | forms: save a form | v15+v16 | docstring lacks argument lines; no methods=; types: form (JSON text or Document type); not in AgentApiRules | fix in place | Keep (atomic save with field sync). Use a typed dict, not dict / str. Make it POST. |
| `api.form.set_published` | any (no methods=) | UI(1) | forms: publish or unpublish | v15+v16 | docstring lacks argument lines; no methods=; not in AgentApiRules; no test found | merge into forms.save_form | A flag of the form. One save method serves both. |
| `api.form.test_submit_form` | any (no methods=) | www(1); www: crm_form.html | forms: dry-run a submission in the preview | v15+v16 | docstring lacks argument lines; no methods=; types: values (JSON text or Document type); not in AgentApiRules; no test found | keep UI-shaped | Builder preview. Name starts with test_ (a test runner may pick it up). Make it POST. |

### home (18)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.home.ask_flow` | POST | UI(1) | home: start an Ask Flow chat | v16 only | no docstring; not in AgentApiRules | keep | A real task (starts a Flow session). |
| `api.home.get_ask_flow` | any (no methods=), read_only | UI(1) | home: is Ask Flow available | v16 only | no docstring; no methods=; not in AgentApiRules | merge into home.get_brief | The UI needs this flag with the brief. |
| `api.home.get_brief` | any (no methods=), read_only | UI(1); python(1) | home: my brief (tabs and rows) | v16 only | no docstring; no methods=; not in AgentApiRules | keep | The home screen task. Check the response size in the home round. |
| `api.home.get_brief_count` | any (no methods=), read_only | UI(1); python(1) | home: count of one brief tab | v16 only | no docstring; no methods=; not in AgentApiRules | keep | Small and typed. |
| `api.home.get_brief_records` | any (no methods=), read_only | UI(1); python(1) | home: rows of one brief tab | v16 only | no docstring; no methods=; not in AgentApiRules; return type is bare list | keep | Returns list; add the row keys to the docstring. Check bounded output. |
| `api.home.get_counts` | any (no methods=), read_only | tests only | home: counts for the badges | v16 only | no docstring; no methods=; not in AgentApiRules | remove? | No caller outside tests. The UI reads counts from get_brief and get_ask_flow. Released on v16 only. |
| `api.home.get_default_layout` | any (no methods=) | UI(1) | home: default layout of a role | v16 only | no docstring; no methods=; no read_only; not in AgentApiRules | keep UI-shaped | Admin rendering data. Add GET and read_only. |
| `api.home.get_layout` | any (no methods=) | UI; python (home layout) | home: my home layout | v16 only | no docstring; no methods=; no read_only; not in AgentApiRules | keep UI-shaped | Rendering data. Add GET and read_only. |
| `api.home.get_tab` | any (no methods=), read_only | UI(1); docs/skills | home: data of one widget tab | v16 only | no docstring; no methods=; not in AgentApiRules | keep UI-shaped | Widget rendering data. |
| `api.home.get_widget` | any (no methods=), read_only | UI(1); docs/skills | home: data of one widget | v16 only | no docstring; no methods=; types: filters (JSON text or Document type); not in AgentApiRules | keep UI-shaped | Widget rendering data. Type filters (dict / str is JSON text). |
| `api.home.reset_default_layout` | POST | UI(1) | home: reset the default layout of a role | v16 only | no docstring; not in AgentApiRules | keep UI-shaped | Admin rendering state. |
| `api.home.reset_layout` | POST | UI(1) | home: reset my home layout | v16 only | no docstring; not in AgentApiRules | keep UI-shaped | Rendering state. |
| `api.home.save_default_layout` | POST | UI(1) | home: save the default layout of a role | v16 only | no docstring; types: layout (JSON text or Document type); not in AgentApiRules | keep UI-shaped | Admin rendering state. Type the layout. No manager check shown in the wrapper (check HomeLayout). |
| `api.home.save_layout` | POST | UI(1) | home: save my home layout | v16 only | no docstring; types: layout (JSON text or Document type); not in AgentApiRules | keep UI-shaped | Rendering state. Type the layout (list / str is JSON text). |
| `api.home.set_brief_doctype` | POST | UI(1); python(1) | home: remember the brief doctype | v16 only | no docstring; no return type; not in AgentApiRules | merge into home.set_brief | Same as set_brief_tab. |
| `api.home.set_brief_tab` | POST | UI(1); python(1) | home: remember the brief tab | v16 only | no docstring; no return type; not in AgentApiRules | merge into home.set_brief | Two one-line setters for one preference. One method with tab and doctype. |
| `api.home.set_landing_page` | POST | UI(1) | home: set my landing page | v16 only | docstring lacks argument lines; no return type; not in AgentApiRules | keep | Follows POST. Add AgentApiRules. |
| `api.home.set_morning_digest` | POST | UI(1) | home: switch the morning digest | v16 only | no docstring; no return type; not in AgentApiRules | fix in place | Add docstring. |

### integrations (3)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.connector.return_to_connector` | GET | external: MCP gateway | connector: send a signed-in AI-app user back to the gateway | v16 only | first docstring line too long; docstring lacks argument lines; no return type; not in AgentApiRules | keep | Called by the MCP gateway redirect (external). Add arg docstring line and a return type. |
| `api.whatsapp.is_whatsapp_enabled` | any (no methods=) | UI(1) | whatsapp: is the WhatsApp app set up | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | merge into one whatsapp status method | Two flags the SPA reads together. One method returns both. |
| `api.whatsapp.is_whatsapp_installed` | any (no methods=) | UI(1) | whatsapp: is the WhatsApp app installed | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | merge into one whatsapp status method | Same as is_whatsapp_enabled. |

### lead and deal (8)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.exchange_rate.get_exchange_rate` | any (no methods=) | python(2); python only | deal and organization: exchange rate | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; network fetch | remove? | No caller over HTTP; deal and organization call it as plain Python. Make it a plain function. Released, so decide with a wrapper. |
| `fcrm.doctype.crm_deal.api.get_deal_contacts` | any (no methods=) | UI(1) | deal: contacts of a deal with emails and phones | v15+v16 | docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; N+1; unbounded | fix in place | Keep as the deal contacts read. One query plus one doc load per contact (N+1) and no limit. Add GET, read_only, return type. |
| `fcrm.doctype.crm_deal.crm_deal.add_contact` | any (no methods=) | UI(1); skill frappe-crm; docs/skills | deal: add a contact | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; returns True | fix in place | Keep. Make it POST. Return the contacts, not True. Offer creating the contact in the same call (the UI chains two). |
| `fcrm.doctype.crm_deal.crm_deal.create_deal` | any (no methods=) | page-script(1); page-script: crm_deal/list.js; docs/skills | deal: create a deal with contact and organization | v15+v16 | first docstring line too long; docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; dict argument | fix in place | Keep (atomic). Type the doc, make it POST, add arg lines. It also calls insert with ignore_permissions. |
| `fcrm.doctype.crm_deal.crm_deal.remove_contact` | any (no methods=) | UI(1); skill frappe-crm; docs/skills | deal: remove a contact | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; returns True | fix in place | Keep. Make it POST. Return the contacts. |
| `fcrm.doctype.crm_deal.crm_deal.set_primary_contact` | any (no methods=) | UI(1); skill frappe-crm; docs/skills | deal: set the primary contact | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; returns True | fix in place | Keep. Make it POST. Return the contacts. |
| `fcrm.doctype.crm_lead.crm_lead.convert_to_deal` | any (no methods=) | UI(1); page-script(1); python(3); page-script: crm_lead/record.js; docs/skills | lead: convert a lead to a deal | v15+v16 | docstring lacks argument lines; no methods=; no return type; types: doc, deal (JSON text or Document type); not in AgentApiRules | fix in place | Keep (atomic, a real task). Type the arguments (Document, str / dict are not real types). Make it POST, add return type. |
| `fcrm.doctype.crm_products.crm_products.get_product_rate_details` | any (no methods=) | page-script(1); page-script: salesRecord.js | deal: product rate for a deal | v15+v16 | no docstring; no methods=; no read_only; not in AgentApiRules | fix in place | Keep. Add docstring, GET, read_only. |

### lead syncing (4)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `lead_syncing.doctype.failed_lead_sync_log.failed_lead_sync_log.FailedLeadSyncLog.retry_sync` | any (no methods=) | UI(1); doctype-js(1) | lead sync: retry a failed lead | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method used by the settings page and a desk button. |
| `lead_syncing.doctype.lead_sync_source.facebook.fetch_and_store_pages_from_facebook` | any (no methods=) | python(1); python only | lead sync: fetch Facebook pages | v15+v16 | no docstring; no methods=; not in AgentApiRules; no test found | remove? | Only the LeadSyncSource doc calls it, in Python. Drop the whitelist. Released. |
| `lead_syncing.doctype.lead_sync_source.facebook.get_pages_with_forms` | any (no methods=) | none | lead sync: Facebook pages with forms | v15+v16 | no docstring; no methods=; no read_only; not in AgentApiRules; no test found | remove | No caller anywhere. Released, so keep a wrapper one release. |
| `lead_syncing.doctype.lead_sync_source.lead_sync_source.LeadSyncSource.sync_leads` | any (no methods=) | UI(1); doctype-js(1) | lead sync: sync now | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for the settings page and a desk button. |

### lists and views (28)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.doc.get_data` | any (no methods=) | UI: ViewControls.vue (export); tests | lists: old list data | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no read_only; no return type; types: columns, rows, kanban_columns, kanban_fields, view (JSON text or Document type); not in AgentApiRules | remove | Deprecated, replaced_by list_view.get_list_view. ViewControls.vue:613 still calls it for the export, so move that call first. Released, so keep the wrapper one release. |
| `api.doc.get_fields` | any (no methods=) | UI(2) | settings: fields of a doctype for a picker | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found; whole DocField docs; unbounded | fix in place | Used by two settings pages. Return lean rows (fieldname, label, fieldtype, options) and not whole DocField docs. Add docstring, GET, read_only. |
| `api.doc.get_filterable_fields` | any (no methods=) | tests-only (comments in frappe/ui name it) | lists: old filter fields | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; wrapper | remove | Deprecated wrapper. No UI caller (frappe/ui ports it in TypeScript). Released. |
| `api.doc.get_group_by_fields` | any (no methods=) | tests-only | lists: old group-by fields | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; wrapper | remove | Deprecated wrapper. No caller. Released. |
| `api.doc.get_quick_filters` | any (no methods=) | tests-only | lists: old quick filters | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; wrapper | remove | Deprecated wrapper. No caller. Released. |
| `api.doc.sort_options` | any (no methods=) | tests-only | lists: old sort options | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; wrapper | remove | Deprecated wrapper. No UI caller. Released. |
| `api.doc.update_quick_filters` | POST | tests-only | lists: old save quick filters | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no return type; types: quick_filters, old_filters (JSON text or Document type); not in AgentApiRules; wrapper | remove | Deprecated wrapper. No caller. Released. |
| `api.list_view.get_breakdown` | GET | UI(1) | lists: group and aggregate | develop-only | no read_only | keep | Follows the rules. |
| `api.list_view.get_column_fields` | GET | python(1); python only | lists: column fields | develop-only | no read_only | remove | Only doc.get_data (a deprecated wrapper) calls it. Develop-only, so it can go outright when the wrapper goes. |
| `api.list_view.get_filter_fields` | GET | UI(4); python(1) | lists: filterable fields | develop-only | no read_only | keep UI-shaped | List control data, as get_sort_fields. |
| `api.list_view.get_group_by_fields` | GET | UI(1); python(1) | lists: group-by fields | develop-only | no read_only | keep UI-shaped | List control data, as get_sort_fields. |
| `api.list_view.get_kanban_view` | GET/POST | UI(2); docs/skills | lists: kanban columns and cards | develop-only | no read_only | keep | Follows the rules. |
| `api.list_view.get_list_scripts` | GET | UI(1); python(1) | lists: page scripts of a list | develop-only | no read_only | keep | Follows the rules. |
| `api.list_view.get_list_view` | GET/POST | UI(3); python(1); docs/skills | lists: one page of a list or card view | develop-only | no read_only | keep | The list task. Follows the rules. |
| `api.list_view.get_quick_filters` | GET | UI(1); python(1) | lists: quick filters | develop-only | no read_only | keep UI-shaped | List control data, as get_sort_fields. |
| `api.list_view.get_sort_fields` | GET | UI(1); python(1) | lists: sortable fields | develop-only | no read_only | keep UI-shaped | List control data. The list screen makes 4 to 6 meta calls on open; one controls response would cut them. |
| `api.list_view.get_views` | GET | tests-only (the UI calls crm.api.views.get_views) | lists: saved views | develop-only | no read_only | merge with crm.api.views.get_views | Twin: list_view.get_views delegates to api.views.get_views, which the UI calls. Keep one (list_view) and make views.get_views the wrapper (released). |
| `api.list_view.set_default_columns` | POST | UI(1) | lists: save default columns | develop-only | none | keep | Follows the rules. |
| `api.list_view.set_quick_filters` | POST | UI(2); python(1) | lists: save quick filters | develop-only | none | keep | Follows the rules. |
| `api.views.get_views` | any (no methods=) | UI(1); python(3) | lists: saved views (SPA store) | v15+v16 | first docstring line too long; no methods=; no read_only; no return type; not in AgentApiRules | merge with crm.api.list_view.get_views | Twin of list_view.get_views. The SPA store calls this path, so repoint it and keep this as a wrapper (released). |
| `fcrm.doctype.crm_view_settings.crm_view_settings.create` | any (no methods=) | UI(3); docs/skills | views: create a view | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; JSON-text view dict | merge into one list_view.save_view | create, update and create_or_update_standard_view differ by a flag. Each takes a whole view dict with JSON-string fields. One typed method. |
| `fcrm.doctype.crm_view_settings.crm_view_settings.create_or_update_standard_view` | any (no methods=) | UI(2) | views: save the standard view | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; JSON-text view dict | merge into one list_view.save_view | Same as create and update for the standard view. |
| `fcrm.doctype.crm_view_settings.crm_view_settings.delete` | any (no methods=) | UI(2) | views: delete a view | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules | fix in place | Keep as delete_view. Make it POST and move to list_view. |
| `fcrm.doctype.crm_view_settings.crm_view_settings.fetch_and_update_kanban_columns` | any (no methods=) | UI(1) | views: refresh kanban columns | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; no test found | keep UI-shaped | Kanban screen action. Make it POST. |
| `fcrm.doctype.crm_view_settings.crm_view_settings.pin` | any (no methods=) | UI(3) | views: pin a view | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; no test found | merge into one list_view.save_view | A flag on the view. |
| `fcrm.doctype.crm_view_settings.crm_view_settings.public` | any (no methods=) | UI(2); docs/skills | views: make a view public | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules | merge into one list_view.save_view | A flag on the view. UI toggles it with one call after another. |
| `fcrm.doctype.crm_view_settings.crm_view_settings.set_as_default` | POST | UI(2) | views: make a view my default | v15+v16 | first docstring line too long; no return type; not in AgentApiRules | keep | Follows POST and has a docstring. Move to list_view. |
| `fcrm.doctype.crm_view_settings.crm_view_settings.update` | any (no methods=) | UI(3); docs/skills | views: update a view | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; JSON-text view dict | merge into one list_view.save_view | See create. |

### notifications (3)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.notifications.get_notifications` | GET | UI(1) | notifications: my latest 50 | v15+v16 | no read_only | keep | Follows the rules. Drop the deprecated keys in a later release. |
| `api.notifications.get_unread_count` | GET | UI(1) | notifications: unread count | v16 only | no read_only | keep | Follows the rules. |
| `api.notifications.mark_as_read` | POST | UI(1) | notifications: mark as read | v15+v16 | none | keep | Follows the rules. |

### onboarding (5)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.onboarding.get_first_deal` | any (no methods=) | tests only | onboarding: first deal | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | remove | No caller. Same as get_first_lead. |
| `api.onboarding.get_first_lead` | any (no methods=) | tests only | onboarding: first unconverted lead | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | remove | No caller. The checklist that used it was removed (fd97f2f21). Released, so keep a wrapper one release. |
| `api.trial_feedback.receive_trial_feedback` | POST, guest | python(1); other-app:frappe (frappe_providers/trial_feedback.py) | trial: receive feedback from a trial site | v16 only | first docstring line too long; docstring lacks argument lines; not in AgentApiRules; guest | keep | Called by Frappe's billing code on another site. Keep the path; it is an external contract. |
| `api.trial_feedback.submit_trial_feedback` | POST | UI(1) | trial: send my trial feedback to Frappe | v16 only | docstring lacks argument lines; not in AgentApiRules | keep | Follows the rules. Add AgentApiRules. |
| `www.crm.get_context_for_dev` | POST, guest | UI(1); frontend vite dev | dev: boot data for the Vite dev server | v15+v16 | no docstring; no return type; not in AgentApiRules; no test found; guest | keep UI-shaped | Developer mode only (throws otherwise). Guest. |

### record (20)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.delete_attachment` | DELETE/POST | UI(1) | record: remove one attachment from a record | v15+v16 | no docstring; no return type; not in AgentApiRules; no test found | fix in place | Move to the record package. Add POST only and a docstring. Frappe's File delete does not check the parent's write right, so keep the check. |
| `api.doc.add_seen` | any (no methods=) | tests-only | record: old mark as seen | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; wrapper | remove | Deprecated wrapper for record.mark_as_seen. No caller. Released. |
| `api.doc.delete_bulk_docs` | any (no methods=) | tests-only | record: old bulk delete | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no return type; types: items (JSON text or Document type); not in AgentApiRules; wrapper | remove | Deprecated wrapper for record.delete_records. No caller. Released. |
| `api.doc.get_assigned_users` | any (no methods=) | tests-only | record: old get assignees | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; wrapper | remove | Deprecated wrapper for record.get_assignees. No caller. Released. |
| `api.doc.get_linked_docs_of_document` | any (no methods=) | tests-only | record: old linked docs | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; wrapper | remove | Deprecated wrapper for record.get_linked_records. No caller. Released. |
| `api.doc.remove_assignments` | any (no methods=) | tests-only | record: old remove assignees | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no return type; types: assignees (JSON text or Document type); not in AgentApiRules; wrapper | remove | Deprecated wrapper for record.remove_assignees. No caller. Released. |
| `api.doc.remove_linked_doc_reference` | any (no methods=) | tests-only | record: old unlink | v15+v16 | deprecated wrapper (replaced_by); docstring lacks argument lines; no methods=; no return type; types: items (JSON text or Document type); not in AgentApiRules; wrapper | remove | Deprecated wrapper for record.unlink_records. No caller. Released. |
| `api.get_file_uploader_defaults` | any (no methods=) | UI(3) | files: defaults for the upload dialog | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found | keep UI-shaped | Pure rendering data for the uploader. |
| `api.record.delete_records` | POST | UI(1); python(1) | record: delete records | develop-only | none | keep | Follows the rules. |
| `api.record.get_activities` | GET | UI(1); python(2); docs/skills | record: the timeline | develop-only | no read_only | keep | Generic record API. Follows the rules. |
| `api.record.get_assignees` | GET | UI(1); python(1) | record: who is assigned | develop-only | no read_only | keep | Generic record API. Follows the rules. |
| `api.record.get_connection_count` | GET | UI(1); python(1) | record: exact connection count | develop-only | no read_only | keep | Follows the rules. |
| `api.record.get_connections` | GET | UI(2); python(1) | record: connections grouped by doctype | develop-only | no read_only | keep | Follows the rules. |
| `api.record.get_link_titles` | GET | UI(1); python(2) | record: titles of linked values | develop-only | no read_only | keep | Follows the rules. |
| `api.record.get_linked_records` | GET | UI(1); python(2) | record: records that link here (flat) | develop-only | no read_only | keep | Follows the rules. Check overlap with get_connections. |
| `api.record.get_linking_doctypes` | GET | UI(2); python(1) | record: doctypes I can link a new record to | develop-only | no read_only | keep | Follows the rules. |
| `api.record.mark_as_seen` | POST | UI(1); python(1) | record: mark seen | develop-only | none | keep | Generic record API. Follows the rules. |
| `api.record.remove_assignees` | POST | UI(3); python(1) | record: unassign people | develop-only | none | keep | Generic record API. Follows the rules. |
| `api.record.unlink_records` | POST | UI(1); python(1) | record: unlink records | develop-only | none | keep | Follows the rules. |
| `api.record.update_record` | POST | UI(1) | record: update fields with conflict check | develop-only | none | keep | Generic record API. Follows the rules. |

### record page (12)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.page_layout.get_my_page_layout` | GET, read_only | UI(1); docs/skills | record page: my layout of a page | develop-only | none | keep | Follows the rules. |
| `api.page_layout.reset_my_page_layout` | POST | UI(1); docs/skills | record page: reset my layout | develop-only | none | keep | Follows the rules. |
| `api.page_layout.save_my_page_layout` | POST | UI(1); docs/skills | record page: save my layout | develop-only | none | keep | Follows the rules. |
| `api.scripts.check_script` | GET/POST, read_only | UI(4); docs/skills | scripts: check a script | develop-only | none | keep | Follows the rules. |
| `api.scripts.delete_script` | POST | UI(1) | scripts: delete a script | develop-only | none | keep | Follows the rules. |
| `api.scripts.get_script_context` | GET, read_only | UI(3); python(1); docs/skills | scripts: context to run page scripts | develop-only | none | keep | Follows the rules. |
| `api.scripts.get_scripts` | GET, read_only | UI(2); docs/skills | scripts: list page scripts | develop-only | none | keep | Follows the rules. |
| `api.scripts.reorder_scripts` | POST | UI(1) | scripts: reorder scripts | develop-only | none | keep | Follows the rules. |
| `api.scripts.save_script` | POST | UI(5); python(2); docs/skills | scripts: save a script | develop-only | none | keep | Follows the rules. |
| `fcrm.doctype.crm_fields_layout.crm_fields_layout.get_fields_layout` | GET | UI(10); python(1); docs/skills | record page: fields layout | v15+v16 | no read_only | keep | Follows the rules. |
| `fcrm.doctype.crm_fields_layout.crm_fields_layout.get_sidepanel_sections` | GET | UI(1); docs/skills | record page: side panel sections | v15+v16 | no read_only | keep | Follows the rules. |
| `fcrm.doctype.crm_fields_layout.crm_fields_layout.save_fields_layout` | POST | UI(4) | record page: save fields layout | v15+v16 | JSON text in layout (str) | keep | Follows the rules. |

### search and palette (7)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.command_palette.get_record_actions` | GET | UI(1) | palette: actions on one record | develop-only | no read_only | keep UI-shaped | Palette rendering data (statuses, emails, phones). |
| `api.command_palette.get_related_records` | GET | UI(1) | palette: records related to the open record | develop-only | no read_only | keep UI-shaped | Overlaps record.get_connections (grouped, capped). Decide in the record round whether one serves both. |
| `api.command_palette.get_searchable_doctypes` | GET | UI(1) | palette: which doctypes search covers | develop-only | no read_only | keep UI-shaped | Palette setup data. |
| `api.command_palette.save_recent_items` | POST | UI(1) | palette: remember recent items | develop-only | none | keep UI-shaped | Palette state. Develop-only. |
| `api.command_palette.search` | GET/POST | UI(1) | palette: grouped search for the command palette | v15+v16 | no read_only | keep UI-shaped | Grouped result shape is for the palette. Agents use search_records. |
| `api.command_palette.search_activity` | GET | UI(1) | search: find text in timelines | develop-only | no read_only | keep | A real task. Check overlap with record.get_activities in the activities round. |
| `api.command_palette.search_records` | GET/POST, read_only | UI(1); docs/skills | search: find records by text | develop-only | none | keep | A real task and agent-friendly. Follows the rules. |

### session and auth (2)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.auth.oauth_providers` | GET/POST, guest | none | none (login page social buttons) | v15+v16 | no docstring; no read_only; no return type; not in AgentApiRules; no test found; guest; HTML in a response key | remove? | No caller. The SPA login page was removed (1cafab1fd) and Frappe's login page is used. Guest endpoint, so an outside client may still call it. Released, so it needs a wrapper first. |
| `api.get_translations` | GET/POST, guest | none | none (translations for the SPA) | v15+v16 | no docstring; no read_only; no return type; not in AgentApiRules; no test found; guest | remove? | No caller in CRM or the other apps. The SPA reads translations from boot data (crm/www/crm.py). Guest endpoint, so an outside client may still call it. Released, so it needs a wrapper first. |

### settings (7)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.assignment_rule.duplicate_assignment_rule` | any (no methods=) | UI(1) | settings: duplicate an assignment rule | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; returns a full doc | fix in place | Keep as the atomic copy task. Make it POST, return the new name (it returns the whole doc), add a docstring. |
| `api.assignment_rule.get_assignment_rules_list` | any (no methods=) | UI(1) | settings: list assignment rules | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | use generic API | frappe.client.get_list on Assignment Rule gives the same rows. users_exists is a UI badge. It checks one read right and then uses get_all. |
| `api.automation.permitted_doctype_query` | any (no methods=) | UI(1) | automation: Link-field search query for doctypes | develop-only | first docstring line too long; docstring lacks argument lines; no methods=; no read_only; not in AgentApiRules | keep UI-shaped | Frappe's Link query contract (search_link style). Must stay whitelisted for the field. |
| `api.settings.create_email_account` | any (no methods=) | UI(1) | settings: connect an email account | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; error returned as text; dict argument | fix in place | Keep (atomic, checks credentials). Type the data. Raise on a bad service, not return a string. Make it POST. |
| `fcrm.doctype.crm_holiday_list.crm_holiday_list.CRMHolidayList.get_weekly_off_dates` | any (no methods=) | doctype-js(1); doctype-js: crm_holiday_list.js | holiday list: fill weekly off days | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for a desk button. Not an API task. |
| `fcrm.doctype.crm_holiday_list.crm_holiday_list.save_holiday_list` | any (no methods=) | UI(1) | holiday list: save with rename | develop-only | no docstring; no methods=; no return type; not in AgentApiRules | fix in place | Keep (atomic save and rename). Make it POST, type values, add docstring. |
| `fcrm.doctype.fcrm_settings.fcrm_settings.FCRMSettings.restore_defaults` | any (no methods=) | doctype-js(1); doctype-js: fcrm_settings.js | settings: restore defaults | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for a desk button. |

### sidebar (4)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.sidebar.get_sidebar` | GET | UI(2) | sidebar: my sidebar | develop-only | no read_only; not in AgentApiRules | keep | Follows the rules. Add AgentApiRules. |
| `api.sidebar.get_sidebar_layer` | GET | UI(1); python(1) | sidebar: one layer of the sidebar | develop-only | no read_only; not in AgentApiRules | keep | Follows the rules. Add AgentApiRules. |
| `api.sidebar.save_sidebar_layer` | POST | UI(1); python(1) | sidebar: save a layer | develop-only | not in AgentApiRules | keep | Follows the rules. Add AgentApiRules. |
| `api.sidebar.search_sidebar_doctypes` | GET | UI(1) | sidebar: search doctypes to add | develop-only | docstring lacks argument lines; no read_only; not in AgentApiRules | keep | Follows the rules. Add AgentApiRules. |

### telephony (19)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `fcrm.doctype.crm_call_log.crm_call_log.create_lead_from_call_log` | POST | page-script(1); docs/skills | telephony: create a lead from a call log | v15+v16 | none | keep | Follows the rules. |
| `fcrm.doctype.crm_call_log.crm_call_log.get_call_log` | GET, read_only | page-script(1); docs/skills | telephony: one call log | v15+v16 | none | keep | Follows the rules. |
| `fcrm.doctype.crm_twilio_settings.crm_twilio_settings.CRMTwilioSettings.fetch_applications` | any (no methods=) | UI(1) | twilio: fetch applications | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for a settings button. |
| `integrations.api.add_note_to_call_log` | POST | UI(2); page-script(1); page-script: callCommands.js | telephony: add a note to a call log | v15+v16 | no return type | keep | Follows the rules. |
| `integrations.api.add_task_to_call_log` | POST | UI(1); page-script(1); page-script: callCommands.js | telephony: add a task to a call log | v15+v16 | no return type | keep | Follows the rules. |
| `integrations.api.get_contact_by_phone_number` | GET | UI(2); python(1) | telephony: find the contact for a number | v15+v16 | no read_only | keep | Used by the SPA. Follows the rules. |
| `integrations.api.get_contact_lead_or_deal_from_number` | GET | tests only | telephony: match a number to a record (tuple) | v15+v16 | no read_only; tuple response (no real keys) | merge into get_contact_by_phone_number | No caller. get_contact_by_phone_number returns the same match with named keys. This one returns a bare tuple. |
| `integrations.api.get_recording_url` | GET | python(1); python builds the URL | telephony: recording audio proxy | v15+v16 | no read_only; returns a Response | keep | Opened as a URL from the call log. Not a data API. |
| `integrations.api.is_call_integration_enabled` | GET | UI(1) | telephony: which call integrations are on | v15+v16 | no read_only | keep | Follows the rules. |
| `integrations.api.set_default_calling_medium` | POST | UI(1) | telephony: set my default calling medium | v15+v16 | none | keep | Follows the rules. |
| `integrations.exotel.handler.handle_request` | GET/POST, guest | external: Exotel | telephony: Exotel call webhook | v15+v16 | no docstring; no return type; not in AgentApiRules; guest | keep | External webhook (guest, verified by a token). Not offered to the agent. |
| `integrations.exotel.handler.is_integration_enabled` | any (no methods=) | python only | telephony: is Exotel on | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules | merge into integrations.api.is_call_integration_enabled | That method already returns the Exotel flag. No caller of this one over HTTP. |
| `integrations.exotel.handler.make_a_call` | POST | UI(1) | telephony: place an Exotel call | v15+v16 | no docstring; no return type; not in AgentApiRules | keep | Used by the call button. Add docstring and a return type. |
| `integrations.twilio.api.generate_access_token` | any (no methods=) | UI(1) | telephony: Twilio access token for the browser | v15+v16 | no methods=; no read_only; no return type; not in AgentApiRules; no test found; mixed ok/error dict | keep UI-shaped | Rendering data for the call widget. Add GET and return type. |
| `integrations.twilio.api.is_enabled` | any (no methods=) | python(1); python only | telephony: is Twilio on | v15+v16 | no docstring; no methods=; no read_only; no return type; not in AgentApiRules; no test found | merge into integrations.api.is_call_integration_enabled | Same. No HTTP caller (Python uses it inside the Twilio package). |
| `integrations.twilio.api.twilio_incoming_call_handler` | POST, guest | external: Twilio | telephony: Twilio incoming call webhook | v15+v16 | no docstring; no return type; not in AgentApiRules; guest | keep | External webhook (guest). |
| `integrations.twilio.api.update_call_status_info` | POST, guest | python(1); external: Twilio | telephony: Twilio call status webhook | v15+v16 | no docstring; no return type; not in AgentApiRules; guest | keep | External webhook (guest). |
| `integrations.twilio.api.update_recording_info` | POST, guest | python(1); external: Twilio | telephony: Twilio recording webhook | v15+v16 | no docstring; no return type; not in AgentApiRules; no test found; guest | keep | External webhook (guest). |
| `integrations.twilio.api.voice` | POST, guest | python(1); external: Twilio | telephony: Twilio voice webhook | v15+v16 | first docstring line too long; no return type; not in AgentApiRules; no test found; guest | keep | External webhook (guest). Not offered to the agent. |

### users and invitations (9)

| Path | HTTP | Callers | Task | Release | Conventions failed | Verdict | Reason |
|---|---|---|---|---|---|---|---|
| `api.accept_invitation` | GET, guest | external: invite email link (/api/method/crm.api.accept_invitation?key=); python builds the link | users: accept an invitation from the email link | v15+v16 | no docstring; no return type; not in AgentApiRules; write on GET | keep UI-shaped | GET redirect target of the invite email. It writes on GET by design (sets flags.commit). Not for the agent. |
| `api.invite_by_email` | any (no methods=) | UI(2); docs/skills | users: invite people by email | v15+v16 | no docstring; no methods=; no return type; not in AgentApiRules; no test found; comma-string argument | fix in place | Make it POST. Take a list of emails, not a comma string. Return typed keys. Add a docstring. |
| `api.session.get_user_info` | any (no methods=) | UI(1) | users: name and image of some users | v15+v16 | docstring lacks argument lines; no methods=; no read_only; no return type; types: users (JSON text or Document type); not in AgentApiRules; no test found | use generic API | frappe.client.get_list on User gives the same fields. Caps at 200 already. |
| `api.session.get_users` | any (no methods=) | UI(1); docs/skills | users: all users with roles for the SPA | v15+v16 | docstring lacks argument lines; no methods=; no read_only; no return type; not in AgentApiRules; no test found; tuple response; unbounded with include_all | fix in place | UI-shaped and heavy: returns a (users, crm_users) pair, per-user roles, and with include_all every enabled user. Return one list with an is_crm_user key. Add GET, read_only, return type. |
| `api.user.add_existing_users` | any (no methods=) | UI(1); docs/skills | users: add existing users to CRM | v15+v16 | first docstring line too long; docstring lacks argument lines; no methods=; no return type; types: users (JSON text or Document type); not in AgentApiRules | fix in place | Make it POST and take a list (str / list is JSON text). |
| `api.user.change_password` | any (no methods=) | UI(1) | profile: change my password | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules; no test found | fix in place | Make it POST. Return a typed result. |
| `api.user.remove_crm_roles_from_user` | any (no methods=) | UI(1) | users: remove CRM roles from a user | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules | fix in place | Make it POST and add a return type. |
| `api.user.update_user_role` | any (no methods=) | UI(1); docs/skills | users: change a user's CRM role | v15+v16 | docstring lacks argument lines; no methods=; no return type; not in AgentApiRules | fix in place | Make it POST and add a return type. |
| `fcrm.doctype.crm_invitation.crm_invitation.CRMInvitation.accept_invitation` | any (no methods=) | doctype-js: crm_invitation.js (frm.call) | invitation: accept from the desk form | v15+v16 | doc method called by name (rules do not fit); no docstring | keep UI-shaped | Doc method for a desk button. |

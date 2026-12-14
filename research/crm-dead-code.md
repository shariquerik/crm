# CRM dead code and files outside the API

Ticket: [frappe/crm#4089](https://github.com/frappe/crm/issues/4089), part of map [#4087](https://github.com/frappe/crm/issues/4087).
Base: `origin/develop` (worktree branch `research/crm-dead-code`). Read-only research. Nothing is deleted here.
Rule from the map: cleanup changes no API path. Whitelisted methods are in ticket #4090 and are not judged here.

## Summary

| Group | Items | Lines | Door |
|---|---|---|---|
| Frontend files that nothing imports, routes or registers | 43 files | 3,470 | Two-way |
| Tests that only cover those files (plus 4 mocks of a dead page) | 2 test files | 262 | Two-way |
| Old list stack that the kit already replaced (Data Import list and its filter, sort, column, group controls) | 17 files | 3,116 | Two-way, but a swap, not a delete |
| Python with no caller | 1 module, 3 functions | 646 + 58 + 2 | Two-way |
| Leftover files (stubs, assets, docs, configs, a submodule) | 36 stub files plus 11 other items | about 2,800 lines and 5.4 MB | Two-way |
| Old class script runtime, weak-use DocTypes, wired leftovers | 4 topics | not counted | One-way |
| DocTypes with no use | 0 | 0 | One-way (none found) |

Main findings:

1. The generic record page and list moves left 43 frontend files with no importer. About 1,630 lines are the old email composer (`CommunicationArea`, `EmailEditor`, `EmailArea`, and their helpers). They were replaced by the kit `Composer` and the generic timeline.
2. `ViewControls.vue` (1,649 lines) is now used by one page only: `pages/DataImports.vue`. It pulls in 13 more files. The generic list uses the kit `Filter`, `SortBy`, `ColumnSettings`, `QuickFilter` and `GroupBy` already. This is the largest duplicate.
3. No DocType is dead. Every one has a UI, an API, a hook or a link from another DocType. Child tables are used by field name. Four are weakly used (see One-way).
4. `search_sqlite.py`, `live_demo.py`, `demo/`, `telemetry.py`, `trial_feedback`, onboarding and `crm_form` and `crm_book` are all still wired in. None can go.
5. Hooks: every dotted path in `crm/hooks.py` resolves to a real function. No hook points to a missing target.
6. No other app (helpdesk, telephony, whatsapp, erpnext, frappe) imports any candidate. The only calls from other apps into CRM are `crm.api.trial_feedback.receive_trial_feedback` (frappe) and `crm.api.whatsapp.validate_access` (whatsapp comment). Both are whitelisted methods and out of scope.

## Method

- Frontend: a script (not in the repo) built the import graph from `frontend/src/main.js`. It follows static imports, `import()`, template-literal imports, `import.meta.glob`, `@/` and `@pages/` aliases and relative imports. Roots also include every file in `crm/crm_pages` (loaded by glob) and `src/pageScripts/checker/check.js` (the entry of `yarn build:checker`). Comments were removed before parsing.
- Name-based registration: `vite.config.js` uses `frappeui({ lucideIcons: true })`, which installs `unplugin-vue-components` with its default `dirs: src/components`. So any component under `src/components` is available by tag name with no import. The graph adds an edge for each `<TagName>` or `<tag-name>` that has no explicit import in the same file. This showed that `BulkDeleteLinkedDocModal`, `LinkedDocsListView`, `CollapsibleSection`, `Password` and about 30 more files look dead by imports but are live by tag. They are not listed.
- Each candidate was checked by hand with `grep -w` over `frontend/src`, `frontend/tests`, `crm`, `e2e` and `docs`. Examples: the `DialpadIcon` hit in `TwilioCallUI.vue` is inside an HTML comment, so it does not count.
- Python: `ast` walk of every `crm/**/*.py` that is not a test or patch. A top-level function or class counts as unused when its name appears nowhere else outside tests. Whitelisted functions were skipped. Module-level check: dotted path and `from … import` search over all text files. Hook paths were resolved one by one.
- DocTypes: for each of 60 DocTypes: Link and Table fields in other DocTypes, code references outside its own folder and tests, patches, tests.
- Other apps: `git grep` on `origin/develop` of helpdesk, telephony, whatsapp, erpnext, frappe and insights.

## Two-way (delete freely)

Each group below is one suggested PR. Delete the files, then run `yarn test:run`, `yarn build` and lint.

### PR group F1: old email composer (frontend, 1,628 lines + 227 test lines)

Evidence: not imported or tagged by any reachable file. The only references are each other and one test. `composables/oldEmailDrafts.js` names `CommunicationArea` only in a comment. The generic record page uses `RecordComposer` and the kit `Composer`.

| Path | Lines | Evidence |
|---|---|---|
| `frontend/src/components/CommunicationArea.vue` | 493 | No importer. Imports `EmailEditor`, `CommentBox`. |
| `frontend/src/components/EmailEditor.vue` | 528 | Only importer is `CommunicationArea`. |
| `frontend/src/components/Activities/EmailArea.vue` | 301 | No importer. Only a test imports it. |
| `frontend/src/components/Modals/EmailTemplateSelectorModal.vue` | 135 | Only importer is `EmailEditor`. |
| `frontend/src/components/ScheduleSendButton.vue` | 139 | Only importer is `EmailEditor`. |
| `frontend/src/components/Icons/ReplyIcon.vue`, `ReplyAllIcon.vue` | 16 + 16 | Only importer is `EmailArea`. |
| `frontend/tests/unit/emailReplyThreading.test.js` | 227 | Tests only `CommunicationArea`, `EmailArea`, `EmailEditor`. Delete with them. |

Check before merge: `AttachmentItem.vue` and `TextToolsToggle.vue` are still used by `CommentBox.vue`, so they stay.

### PR group F2: old activity header and event popup (467 lines + 35 test lines)

| Path | Lines | Evidence |
|---|---|---|
| `frontend/src/components/Activities/ActivityHeader.vue` | 175 | No importer. Only `tests/unit/activityHeaderLabel.test.js` imports it. |
| `frontend/src/components/MultiActionButton.vue` | 52 | Only importer is `ActivityHeader`. |
| `frontend/src/components/EventNotificationsArea.vue` | 224 | No importer, no tag use, no test. (`Calendar/EventNotifications.vue` is a different, live file.) |
| `frontend/src/components/Icons/EventIcon.vue` | 16 | Only importers are the two files above. |
| `frontend/tests/unit/activityHeaderLabel.test.js` | 35 | Tests `ActivityHeader` only. |

### PR group F3: unused field controls (459 lines)

| Path | Lines | Evidence |
|---|---|---|
| `frontend/src/components/Controls/GeolocationControl.vue` | 422 | The name appears nowhere else in the repo. Not checked: whether the kit field set covers a Geolocation field. |
| `frontend/src/components/Controls/FormattedInput.vue` | 37 | The name appears nowhere else in the repo. |

### PR group F4: unused pages, settings and helpers (434 lines)

| Path | Lines | Evidence |
|---|---|---|
| `frontend/src/components/Settings/SettingsPage.vue` | 199 | No importer, no tag use. |
| `frontend/src/components/Settings/WorkflowAutomations/WorkflowAutomationRuns.vue` | 75 | No importer, no tag use. |
| `frontend/src/pages/GenericPageShell.vue` | 101 | Not in `router.js`. Only four tests `vi.mock` it (`searchAddress`, `settingsAddress`, `breakdownAddress`, `phoneHomeRoute`). Remove the mocks in the same PR. |
| `frontend/src/components/Stepper/index.ts` | 11 | `Stepper.vue` is imported directly everywhere. This barrel has no importer. |
| `frontend/src/types.ts` | 13 | `EmailAccount` interface. No importer (the `./types` imports are other folders' own files). |
| `frontend/src/utils/view.js` | 35 | `getView` here is never imported. `ViewControls` uses the `viewsStore` one. |

Also unused exports, each one line: `fbSourceFields` and `sourceIcon` in `components/Settings/LeadSyncing/leadSyncSourceConfig.js`, `onMobileSidebarClosed` in `composables/settings.js`, `startCase` in `utils/index.js`. Put them in F4.

### PR group F5: unused icon components (23 files, 482 lines)

No importer, no tag use, no string use. The `ConvertIcon` and `InboxIcon` names in `automationStyles.js` are local imports from `~icons/lucide/*`, not these files. The `DialpadIcon` use in `TwilioCallUI.vue` is a comment.

`AddressIcon`, `CertificateIcon`, `CheckCircleIcon`, `ContactIcon`, `ConvertIcon`, `DashboardIcon`, `DialpadIcon` (73), `ExternalLinkIcon`, `GenderIcon`, `InboxIcon`, `InviteIcon`, `LightningIcon`, `LinkIcon` (43), `LocationIcon`, `MaximizeIcon`, `MenuIcon`, `MoneyIcon`, `RightSideLayoutIcon`, `SquareAsterisk`, `StepsIcon`, `TelegramIcon`, `TerritoryIcon`, `WebsiteIcon`. All in `frontend/src/components/Icons/`.

(`EventIcon`, `ReplyIcon`, `ReplyAllIcon` are counted in F1 and F2.)

### PR group K: kit already replaced it, still wired (3,116 lines): swap, then delete

These files are live, so this is not a delete. The generic list, kit `Filter`, `SortBy`, `ColumnSettings`, `QuickFilter` and `GroupBy` cover the same job. One page keeps the old stack: the Data Import list.

Route entry: `/data-import` list (`pages/DataImports.vue`) and the wizard page `pages/DataImport.vue` (routes `DataImports`, `NewDataImport`, `DataImport` in `router.js`). The kit already has `@framework/ui/components/DataImport` (CRM imports it three times).

| Path | Lines | Evidence |
|---|---|---|
| `frontend/src/components/ViewControls.vue` | 1,649 | Only importer is `pages/DataImports.vue`. |
| `frontend/src/components/ListViews/DataImportsListView.vue` | 260 | Only importer is `pages/DataImports.vue`. |
| `frontend/src/components/ColumnSettings.vue` | 312 | Only importer is `ViewControls`. Kit: `@framework/ui/components/ColumnSettings`. |
| `frontend/src/components/SortBy.vue` | 279 | Only importer is `ViewControls`. Kit: `@framework/ui/components/SortBy`. |
| `frontend/src/components/GroupBy.vue` | 75 | Only importer is `ViewControls`. Kit: `@framework/ui/components/GroupBy`. |
| `frontend/src/components/QuickFilterField.vue` | 75 | Only importer is `ViewControls`. Kit: `QuickFilter`. |
| `frontend/src/pages/DataImports.vue` | 147 | Routed. Only user of the old stack. |
| `frontend/src/pages/DataImport.vue` | 125 | Routed. Uses `LegacyDataImport.vue`. |
| `frontend/src/components/LegacyDataImport.vue` | 48 | Only importer is `pages/DataImport.vue`. |
| 8 icons: `AscendingIcon`, `DesendingIcon`, `ColumnsIcon`, `DragIcon`, `ExportIcon`, `QuickFilterIcon`, `ReloadIcon`, `SortIcon` | 150 | Only importers are the files above. |

Computed by removing the two routed pages from the graph: these 17 files become unreachable. `Filter.vue` (803 lines) stays: `Home/Widgets/TeamOverview.vue` still imports it. Swap it for the kit `Filter` in the same PR if the owner wants it gone.

Open point for the owner: whether Data Import moves to the kit `DataImport` list and `ViewControls` goes. It changes the screen, but no API path.

### Other kit duplicates that are still the only path (not dead, not for this cleanup)

These are live. Each has a kit twin that CRM does not import yet. Listed so the swap tickets can find them.

| CRM copy | Lines | Kit replacement | Note |
|---|---|---|---|
| `components/Settings/EmailAdd.vue`, `EmailEdit.vue`, `EmailConfig.vue`, `EmailAccountCard.vue`, `EmailAccountList.vue` | 603 | `@framework/ui/components/EmailAccounts` | `Setup/SetupEmail.vue` already uses the kit. Settings keeps its own. |
| `components/Settings/InviteUserPage.vue` | 217 | `@framework/ui/components/InviteUser` | Kit is not imported by CRM. |
| `components/Notifications.vue` | 136 | `@framework/ui/components/Notifications` | Only `AppSidebar.vue` uses it. |
| `components/SidePanelLayout.vue`, `SidePanelLayoutEditor.vue`, `SidePanel/PanelFieldRow.vue`, `SidePanel/useDetailsTab.js` | 233 + 179 + 91 + n/a | `@framework/ui/components/SidePanel` | The generic record page (`GenericRecord/RecordPanelSections.vue`) still uses the CRM copy. |
| `components/Controls/Link.vue` | 355 | `@framework/ui/components/Link` | 19 importers. |
| `composables/trialCard.js`, `utils/trialCard.js` | 106 | `@framework/ui/components/TrialBanner`, `SignupBanner` | `AppSidebar` and `sidebarNotices` use the CRM copy. |
| `components/Mobile/PhoneNotificationsSheet.vue`, `PhoneYouSheet.vue` | 141 | `@framework/ui/mobile` (`Notifications`, `Profile`) | Not imported by CRM. |

### PR group P: Python with no caller

| Path | Lines | Evidence |
|---|---|---|
| `crm/automation/reference_flows.py` | 646 | No importer, no hook, no test. The docstring says `bench execute crm.automation.reference_flows.install`. It creates 10 sample Automation Flows. Delete if the owner does not run it by hand. |
| `crm/utils/__init__.py`: `parse_phone_number` | 24 | Only `crm/tests/test_utils.py` calls it. No other app does. Delete with its test. |
| `crm/utils/__init__.py`: `are_same_phone_number` | 32 | Same. |
| `crm/integrations/twilio/api.py`: `get_twilio_settings` | 2 | No caller. |

Python helper tied to a whitelisted method with no caller (for ticket #4090): `crm/api/connector.py::is_gateway` is called only by `return_to_connector`. The whitelisted methods with no caller are in #4090. This list is only a pointer: `get_translations`, `oauth_providers`, `return_to_connector`, `get_linked_deals`, `delete_bulk_docs`, `get_linked_docs_of_document`, `remove_assignments`, `remove_linked_doc_reference`, `sort_options`, `update_quick_filters`, `get_counts`, `get_first_deal`, `get_first_lead`, `get_demo_state`, `dismiss_sync_issue`, `set_pinned`, `get_contact_lead_or_deal_from_number`, `twilio_incoming_call_handler`, `get_pages_with_forms`. Some are called by name from outside the repo (OAuth, Twilio webhooks), so do not judge them from this list.

### PR group L: leftover files

| Path | Size | Evidence |
|---|---|---|
| 26 DocType client scripts that are only commented-out boilerplate (`crm/*/doctype/*/*.js`, list in the appendix below) | 205 lines | Every line is blank or `//`. Frappe loads them but they run nothing. Keep any that have code (`crm_deal.js`, `crm_lead.js`, `crm_product.js`, `fcrm_settings.js` and others do). |
| 10 DocType test stubs `crm/*/doctype/*/test_*.py` with only `pass` (for example `crm_industry`, `crm_lead_source`, `fcrm_note`) | 90 lines | Class body is `pass`. |
| `crm/templates/emails/helpdesk_invitation.html` | 24 | No `template="helpdesk_invitation"` anywhere. Only the `.pot` and `.po` files mention it. |
| `crm/public/videos/changeDealStatus.mov`, `convertToDeal.mov` | 2.5 MB | No reference in code or docs. Last change 2025-03-24. |
| `crm/public/images/desk.png` | 11 KB | No reference. |
| `.github/screenshots/MainDealPage.png` | 2.9 MB | Not in `README.md` (the other six screenshots are). |
| `frontend/README.md` | 42 | Text of the `frappe-ui-starter` template (`npx degit netchampfaris/frappe-ui-starter`). Not about CRM. |
| `frontend/tailwind.email.config.js` | 10 | No reference in `package.json`, Vite, PostCSS or CSS. Check that nobody runs it by hand. |
| `frappe-ui` submodule (`.gitmodules`, gitlink `e0c7d6f`) | n/a | The frontend uses npm `frappe-ui@1.3.0`. No script, workflow, alias or README line uses the folder. It is an empty folder in the tree. |
| `.pi/archives/*.md` (5 files) | 2,421 | Marked "old docs preserved verbatim" in `AGENTS.md`. Nothing links to them from code. All last changed 2026-04-19. |
| `frontend/tests/unit` mocks of `GenericPageShell` | 4 lines | Part of F4. |

Not deleted, but stale (owner call): `.pi/PLAN.md` (276), `.pi/ARCHIVE.md` (170), `.pi/APPEND_SYSTEM.md` (42). `AGENTS.md` links to them as live context. They describe the old class-controller format. `.guard/files.toml` guards `.pi/SPEC.md`.

## One-way (owner rules)

### O1: runtime support for old class scripts

Old class and `setupForm` scripts are rows in the `CRM Form Script` DocType. Sites can hold them. The runtime keeps them working and shows a warning.

| Where | Evidence |
|---|---|
| `frontend/src/data/script.js` (633 lines, the class path part), `data/listScript.js` (125), `data/scriptSettings.js` (180), `composables/setupFormScripts.js` | Run the class format. `ListBulkActions.vue` calls `warnOldListScripts`. |
| `frontend/src/components/GenericRecord/customize/notices.js`, `useCustomizePage.js`, `ownLayout.js`, `PageScripts/PageScriptEditor.vue` (`format === 'old'`) | Show the "old script" notice and edit path. |
| `frontend/src/data/SCRIPTING.md` (449 lines) and `.pi/feats/form-scripting/*` (1,956 lines) | Docs of the class format. |
| `crm/tests/test_scripts_api.py` (`TestOldScriptsUntouched`, "Old class" cases) | Tests that old rows stay untouched. |

Why one-way: stored user scripts on live sites. Removing the runtime breaks them with no way back. Needs a data migration or a deprecation period first. Not counted in lines.

### O2: DocTypes with weak use

No DocType has zero use. These have little. Deleting a DocType drops its stored data.

| DocType | Evidence of weak use |
|---|---|
| `CRM Global Settings` (5 fields) | Only `crm/api/list_view.py` reads it. Its only writer is `crm.api.doc.update_quick_filters`, a whitelisted method with no caller (#4090). If that method goes, no code writes new rows. The generic list now uses the kit `QuickFilter`. Ask the owner how quick filters are stored now. |
| `CRM Dashboard` | Used only by `crm/api/dashboard.py` (one record, `Manager Dashboard`) and `Dashboard.vue`. The `CRM Insights Dashboard` child table of `FCRM Settings` is the newer way. |
| `CRM Service Level Priority` (child table) | Used only by `crm_service_level_agreement/utils.py` (one query) and the SLA form. |
| `CRM Product Sync Issue` (child of `ERPNext CRM Settings`) | Used by the ERPNext sync job and one telemetry line. No UI test. |

The other child tables (`CRM Rolling Response Time`, `CRM Insights Dashboard`, `CRM Service Day`, `CRM Telephony Phone`, `CRM Enrichment Domain`, `CRM Enrichment Skip Pattern`, `CRM Enrichment Link Priority`) look unused by name but are used by field name (`rolling_responses`, `insights_dashboards`, `working_hours`, `phone_nos` and so on). Keep them.

### O3: hooks and entry points that look idle but are wired

None of these can go without a decision. Each is live.

| Item | Where it is wired |
|---|---|
| `crm/search_sqlite.py` (271) | `hooks.py`: `sqlite_search`, `doc_events` (DocType, Custom Sidebar), `after_migrate`. |
| `crm/api/live_demo.py` (36) | `hooks.py`: `doc_events["User"]`. Only does something when `demo_username` is set in site config (the live demo site). |
| `crm/demo/` (1,671 lines in 11 files) | `www/crm.py` calls `queue_demo_data`. `fcrm_settings.py` calls `create_demo_data`. Frontend: `composables/demoData.js`, `sidebarNotices.js`, `SetupLeads.vue`. |
| `crm/telemetry.py` (69) | `hooks.py` daily scheduler `capture_feature_state`. Frontend `@framework/ui/telemetry` (36 imports). |
| Trial feedback: `crm/api/trial_feedback.py`, `crm/integrations/trial_feedback.py` (213), `TrialFeedbackForm.vue`, `TrialFeedbackModal.vue` | Hourly `retry_pending_feedback`. frappe calls `crm.api.trial_feedback.receive_trial_feedback`. |
| Onboarding: `crm/api/onboarding.py`, `composables/onboarding.js`, `skills/crm-onboarding` | Kit `useOnboarding`. |
| `crm_form` and `crm_book` pages (`crm/www`, `crm/templates/includes`) | `website_route_rules` in `hooks.py`. |
| `crm/fcrm/workspace/frappe_crm/frappe_crm.json` (133) and `crm/fcrm/sidebar_item_type/*` | Desk workspace "Frappe CRM" plus sidebar types read by `crm/fcrm/sidebar.py`. The workspace is the 2024 desk entry. A site may still have it. Removing the file does not remove the record, so a patch would be needed. |

### O4: other one-way items found

| Item | Why one-way |
|---|---|
| `crm/automation/reference_flows.py` (in group P) | If sites ran it, they hold flows created by it. Deleting the file leaves the flows. Not harmful, but the owner should know. |
| Public exports of `crm/utils/__init__.py` (`parse_phone_number`, `are_same_phone_number`) | Any third-party app could import them. No app in the bench does. Treat as two-way unless the owner wants a deprecation period. |
| `crm/page_scripts/checker/checker.mjs` (6,962 lines) | Generated by `yarn build:checker` from `frontend/src/pageScripts/checker/*`. The sources look unused from `main.js` but are the build entry, so they stay. |

## Not found

- No whole Python module is dead except `reference_flows.py`.
- No frontend page, store, composable or util is dead apart from `utils/view.js`.
- No hook entry points to a missing function.
- No other app imports a CRM non-API symbol.

## Appendix: empty DocType client scripts (26 files, 205 lines)

All lines are blank or comments. Paths under `crm/`:

`domain_enrichment/doctype/crm_enrichment_rule/crm_enrichment_rule.js`, and in `fcrm/doctype/`: `crm_availability_status`, `crm_call_log`, `crm_communication_status`, `crm_dashboard`, `crm_deal_status`, `crm_exotel_settings`, `crm_fields_layout`, `crm_global_settings`, `crm_industry`, `crm_lead_source`, `crm_lead_status`, `crm_lost_reason`, `crm_notification`, `crm_organization`, `crm_product_sync_issue`, `crm_sales_hierarchy`, `crm_service_level_priority`, `crm_task`, `crm_telephony_agent`, `crm_territory`, `crm_twilio_settings`, `crm_view_settings`, `fcrm_note`, and in `lead_syncing/doctype/`: `facebook_lead_form`, `facebook_page`. Each file is `<name>/<name>.js`.

Regenerate the list with: `for f in $(git ls-files 'crm/*/doctype/*/*.js'); do grep -qvE '^\s*(//.*)?$' $f || echo $f; done`.

## Suggested PR order

1. F1 + F2 (old email composer, activity header, event popup). About 2,100 lines. Safe.
2. F3 + F4 + F5 (controls, pages, helpers, icons). About 1,400 lines.
3. L (stubs, assets, submodule, stale docs). Many small files and 5 MB.
4. P (Python). Run server tests.
5. K (Data Import swap, then delete the old list stack). Needs the owner to choose the replacement.
6. O1 to O4 only after owner rulings.

# What to move from desk v2's field kit to develop, in which slices

Research for frappe/crm#3804 (map frappe/crm#3803). Read-only on every checkout. Written 2026-12-02.

## Sources and method

- desk-v2 `18ab622292`; frappe develop tip `origin/develop` = `9a69d67c36`. The detached checkout at `d8a4b74375` is two commits behind: field actions (frappe#48800, merged after it) is not in that tree, so every number here is `git diff origin/develop 18ab622292 -- ui/src`, which is what a slice branch cut from develop would have to apply. Merge base `2b9a3477e3` (2026-11-18).
- Sizes are "diff lines" = added + removed, from `git diff --numstat`. A slice PR is judged by its diff, so a rewritten file counts both ways.
- Develop is not empty: it already holds a first cut of `Fields/`, `FormLayout/`, `Grid/`, `Link/`, `TableMultiSelect/` (from before the merge base). The kit delta is therefore about 4.5k code lines (plus about 6.1k test/story lines), not the 9.8k of the whole desk-v2 branch. Whole `ui/src` delta is 25.8k lines, most of it not kit (`api/`, `cache/`, session, list, settings, DocType editor).

## Short answer

1. The three slices as named in the ticket do not balance. Slice 1 (controls + registry) is about 3.7k added lines on its own, slice 2 (FormLayout) about 570, slice 3 (Grid + TableField) about 130. Proposed split (all under 2,000 diff lines of code, tests and stories excluded):

   | PR | What | Code diff | Tests + stories |
   |---|---|---|---|
   | 1a | Registry, simple controls, read look, format/display helpers, `FormLayout/types.ts` | +1381 / -217 (1.6k) | +2449 / -31 |
   | 1b | Rich controls: Color, Attach/Image, Geolocation, Code, Text Editor, Markdown, `RichText/` | +1489 / -97 (1.6k) | +863 / -2 |
   | 1c | Pickers: Link, Dynamic Link, TableMultiSelect, `Link/`, `TableMultiSelect/`, link create/mark/open | +857 / -122 (1.0k) | +1115 / -0 |
   | 1d | Side panel row that draws the registry's control (new, from desk's `PanelField.vue`) | about 560 new | about 2,100 to port, see below |
   | 2 | FormLayout pipeline | +480 / -94 (0.6k) | +1159 / -90 |
   | 3 | Grid + TableField | +89 / -42 (0.1k) | +217 / -13 |

   Slices 2 and 3 are small enough to ship as one PR (about 0.7k). Slice 1 is four PRs. Order: 1a, then 1b and 1c in parallel, then 2, then 3, then 1d (1d needs 1c's pickers and slice 2's `useFieldDisplay`/`displayValue`, which is in 1a, and `FormLayout/types.ts` keys, also 1a).
2. Taking desk-v2's `ui/` files as they stand would break every other app of develop in three places. Each needs a decision before the first PR:
   - **Network seam.** desk-v2's `Link`, `TableMultiSelect`, `useLinkMark`, `resolveCurrency` and `useDoctypeMeta` call desk's own `/api/v2` wrapper (`ui/src/api`, 1.3k lines) and data cache (`ui/src/cache`, 1.0k lines). Develop has neither, and develop's `/api/v2` has no `/doctype/<doctype>/search` route that `useLinkSearch` needs. These five files must be hand-merged to keep develop's `search_link`/`getdoctype`/`get_value` calls (details in "Desk-only couplings").
   - **Root barrel.** desk-v2's `ui/src/index.ts` has no `export * from "./components/SidePanel"` (the side panel kit exists only on develop). Taking the file deletes CRM's `import { SidePanelField, SidePanelSection } from '@framework/ui'` (`crm frontend/src/components/SidePanelLayout.vue:404`).
   - **Field actions.** Develop (`de47a31e3e`, #48800/#48804) and desk-v2 (`67758b5d85`, `34e3fc5ace`) built two incompatible `FieldAction` contracts with the same names. Develop's stays.
3. New dependency decisions for the owner (one-way doors, see "New peers"): `lowlight` (already transitive in CRM's lockfile), `@codemirror/lang-vue` plus `@codemirror/autocomplete`, `@codemirror/language`, `@lezer/common` (only for the `template:` Code field, recommend leaving out), and `frappe-ui >= 1.1.0` (needed by the FormLayout tab strip). No change to `ui/package.json` `dependencies`.
4. `fields.focus` and per-column overrides are implemented in desk's `frontend/src/recordPage/` and `frontend/src/pages/record/landOnField.ts`, not in `ui/`. The kit only exposes the hooks they land on (section "fields.focus and table.column").

## Slice 1: field controls, registry, side panel row

### Take-or-merge rule

Cherry-picking commits does not work: 355 non-merge commits touch `ui/` between the merge base and desk-v2, most mix `ui/` and `frontend/`, and many mix kit work with the `api/`/`cache` wrapper (for example `8f30cf88d2` makes the currency lookup read the data cache, `12e678238d` makes Link open records through desk's router). The rule is file-level: on a branch cut from `origin/develop`, `git checkout 18ab622292 -- <file>` for files develop has not touched since the base, a hand merge for the files listed below. The reference commits per area are named in each table's notes so the PR body can point at them.

Files develop changed since the base inside the kit folders (hand merge, never "take"):

| File | Develop | desk-v2 | Resolution |
|---|---|---|---|
| `Fields/types.ts` | +45 (FieldAction, FieldRecord, FieldActions, FieldActionsKey, `isEmailField`) | +91/-35 against develop, rewrites the same block with `act`, no `unavailable`, no `isEmailField` | take desk-v2's file, then restore develop's block |
| `Fields/index.ts` | +5 (FieldActionButtons, `isEmailField`, FieldActionsKey) | +28 | merge; `isEmailField` is exported by both `types.ts` (develop) and `dataOptions.ts` (desk-v2), keep one |
| `Fields/FieldActionButtons.vue` (develop only) | new, 71 lines, `Tooltip` + `ActionMenu`, `unavailable` | has `FieldActions.vue` (50 lines) under the same exported name `FieldActionButtons` | keep develop's, do not take `FieldActions.vue` |
| `Fields/FieldBox.vue`, `Fields/fieldBox.ts`, `Link/RecordAnchor.vue` | identical to desk-v2 (landed with #48648) | same | nothing to do |
| `Link/index.ts` | +1 (RecordAnchor) | +3 (also exports `useLinkSearch`) | merge, drop the `useLinkSearch` line from `../../composables` or point it at the v1 rewrite |
| `SidePanel/*` (develop only) | new | absent | keep (desk-v2 has no copy) |
| `composables/useDoctypeMeta.ts` | +1 `subject_field` (`de47a31e3e`) | rewritten onto `/api/v2` meta, drops `subject_field` | do not take; add only the new `DoctypeMeta` keys used by `useLinkCreate` (`autoname`, `issingle`, `istable`, `is_submittable`, `is_virtual`, `in_create`, `show_title_field_in_link`) |
| `composables/usePhone.ts` (develop only) | new | absent | keep |
| `ui/src/index.ts` | +1 (`export * from "./components/SidePanel"`) | removes it, adds session and cache exports | do not take; add nothing from desk-v2's list (all of it is `/api/v2` wrapper) |
| `ui/package.json` | `./socket`, `./AutomationBuilder`, `./mobile` exports | many other exports, peers | merge, see "New peers" |

### 1a. Registry, simple controls, helpers (+1381 / -217)

Files (diff vs develop). All "take desk-v2's file" unless noted:


| File | + | - |
|---|---|---|
| `Fields/AutocompleteField.vue` | 17 | 13 |
| `Fields/CheckField.vue` | 27 | 1 |
| `Fields/DateField.vue` | 20 | 4 |
| `Fields/DatetimeField.vue` | 20 | 4 |
| `Fields/DurationField.vue` | 19 | 5 |
| `Fields/FieldDescription.vue` | 16 | 0 |
| `Fields/NumberField.vue` | 18 | 43 |
| `Fields/PasswordField.vue` | 9 | 4 |
| `Fields/PhoneField.vue` | 15 | 5 |
| `Fields/PickerListFit.vue` | 102 | 0 |
| `Fields/RatingField.vue` | 28 | 5 |
| `Fields/ReadOnlyField.vue` | 61 | 0 |
| `Fields/ReadValue.vue` | 38 | 0 |
| `Fields/SelectField.vue` | 17 | 9 |
| `Fields/TextField.vue` | 88 | 8 |
| `Fields/TextareaField.vue` | 22 | 5 |
| `Fields/TimeField.vue` | 16 | 5 |
| `Fields/bubbleLimiter.ts` | 31 | 0 |
| `Fields/choices.ts` | 11 | 0 |
| `Fields/dataOptions.ts` | 78 | 0 |
| `Fields/durationUnits.ts` | 10 | 0 |
| `Fields/fieldDescription.ts` | 34 | 0 |
| `Fields/fieldTypes.ts` | 15 | 4 |
| `Fields/focusField.ts` | 30 | 0 |
| `Fields/gridColumnWidth.ts` | 35 | 0 |
| `Fields/index.ts` | 28 | 9 |
| `Fields/inputFrame.ts` | 40 | 0 |
| `Fields/parseText.ts` | 8 | 1 |
| `Fields/pickerExternalValue.ts` | 31 | 0 |
| `Fields/readView.ts` | 28 | 0 |
| `Fields/types.ts` | 91 | 35 |
| `Fields/useTextareaGrow.ts` | 39 | 0 |
| `FormLayout/displayValue.ts` | 165 | 0 |
| `FormLayout/emptyValue.ts` | 6 | 0 |
| `FormLayout/formatDefaults.ts` | 44 | 33 |
| `FormLayout/formatNumber.ts` | 14 | 0 |
| `FormLayout/newRowValues.ts` | 5 | 17 |
| `FormLayout/types.ts` | 52 | 1 |
| `FormLayout/useFieldDisplay.ts` | 41 | 0 |
| `utils/sanitize.ts` | 3 | 3 |
| `utils/translate.ts` | 9 | 3 |


Also in 1a, from outside the five folders (follow imports):

- `utils/translate.ts` (+9/-3, takes a context argument), `utils/sanitize.ts` (+3/-3): take.
- `components/RichText/html.ts` (57) and `RichText/index.ts` (3): `FormLayout/displayValue.ts:6`, `Fields/fieldDescription.ts` and `TableField.vue:122` import `htmlToText`/`isEmptyHtml`. The rest of `RichText/` goes in 1b.
- Not in 1a: `FormLayout/resolveCurrency.ts` (reads `../../api` and `../../cache`, goes with slice 2 after the seam is cut), `FormLayout/noValueFields.ts` (slice 2; 40 lines; only `ColumnSettings/getColumnOptions.ts` on develop and desk's `recordPage/` import it).
- Hand edits inside taken files: `FormLayout/formatDefaults.ts` imports `currentSession` from `composables/useSession`. Take the file but replace `readSessionDefaults()` with the `window.sysdefaults` branch only (desk-v2 already keeps that fallback: `c7b23502a0`). `Fields/types.ts` imports `CodeError` from `../../api/envelope` (a 132-line wrapper file): inline the 5-line `CodeError` type instead of taking the wrapper.
- Reference commits: `e9e1faf97b` (Data options), `e406a283b1`, `c8da65663a`, `b820dce41f` (read look), `3701c0f666` (user's date format), `db2f5e0091` (Duration), `35c671e544` and `1014e65099` (panel box on text-like controls), `9742608fcd` (Long Int uses the number control), `6e65b7e7fc` (HTML descriptions).

Tests and stories that come along, by file: see the list below (all 1a rows in `Fields/tests`, the pure-helper tests in `FormLayout/tests`, `ReadOnly.story.vue`). Take desk-v2's version of each.


`DataOptions.story.vue` (+67/-0), `bubbleLimiter.test.ts` (+51/-0), `choices.test.ts` (+66/-0), `colorField.test.ts` (+66/-6), `colorReadView.test.ts` (+47/-0), `colorTrigger.test.ts` (+190/-0), `dataField.test.ts` (+188/-0), `dateFields.test.ts` (+132/-0), `durationField.test.ts` (+75/-0), `fieldBox.test.ts` (+117/-0), `fieldDescription.test.ts` (+89/-0), `fieldErrors.test.ts` (+13/-1), `fieldTypes.test.ts` (+17/-4), `focusField.test.ts` (+80/-0), `gridColumnWidth.test.ts` (+52/-0), `panelControls.test.ts` (+119/-0), `readOnlyField.test.ts` (+257/-0), `readValueSuffix.test.ts` (+22/-0), `textareaField.test.ts` (+192/-0), `DemoCurrencyField.vue` (+6/-4), `ReadOnly.story.vue` (+56/-0), `displayValue.test.ts` (+245/-0), `formatDefaults.test.ts` (+61/-16), `newRowValues.test.ts` (+6/-0), `historyState.test.ts` (+27/-0), `scrollLanding.test.ts` (+69/-0), `sharedState.test.ts` (+139/-0)


### 1b. Rich controls (+1489 / -97)

Take desk-v2's file for each, with one cut. Reference commits: `d21a358acd`, `a534434e3c`, `6804e17d38`, `af72b3e35c`, `bf37a70426` (Text Editor on `frappe-ui/editor`), `7e3007eac9`, `3c34fd073c`, `ff384e4d60` (Color), `0604d3ee89` (code error marks), `0967d621b5` (Geolocation lazy), `86214d2b35` (panel editors).


| File | + | - |
|---|---|---|
| `Fields/AttachField.vue` | 76 | 11 |
| `Fields/CodeEditorField.vue` | 92 | 19 |
| `Fields/ColorField.vue` | 44 | 13 |
| `Fields/ColorPicker.vue` | 208 | 28 |
| `Fields/ColorSwatch.vue` | 22 | 0 |
| `Fields/ColorTrigger.vue` | 97 | 0 |
| `Fields/GeolocationField.vue` | 53 | 19 |
| `Fields/ImageField.vue` | 4 | 1 |
| `Fields/MarkdownEditorField.vue` | 20 | 0 |
| `Fields/TextEditorField.vue` | 65 | 0 |
| `Fields/TextEditorInput.vue` | 216 | 0 |
| `Fields/codeErrorMarks.ts` | 32 | 0 |
| `Fields/colorHex.ts` | 34 | 0 |
| `Fields/fileName.ts` | 10 | 0 |
| `Fields/geolocationSummary.ts` | 22 | 0 |
| `FileUpload/types.ts` | 33 | 6 |
| `RichText/RichTextView.vue` | 103 | 0 |
| `RichText/drawHtml.ts` | 81 | 0 |
| `RichText/highlightTheme.css` | 101 | 0 |
| `RichText/highlighter.ts` | 5 | 0 |
| `RichText/html.ts` | 57 | 0 |
| `RichText/index.ts` | 3 | 0 |
| `RichText/kit.ts` | 83 | 0 |
| `RichText/upload.ts` | 28 | 0 |


Outside the folders, follow imports:

- `components/RichText/` rest: `RichTextView.vue` (103), `drawHtml.ts` (81), `highlightTheme.css` (101), `highlighter.ts` (5), `kit.ts` (83, imports `@tiptap/core` and `frappe-ui/editor`), `upload.ts` (28, imports `defaultTransport` from `FileUpload/useFileUpload`, which develop also exports, so it works unchanged).
- `FileUpload/types.ts` (+33/-6): take only the additive part (`UploadLimitsKey`, `UploadTransportKey`, `attachTo`, `name`, `chunkSize`). Do not take `useFileUpload.ts` (-184, desk-v2 replaces frappe-ui's `useFileUpload` with the `/api/v2` upload wrapper `api/upload.ts`, 238 lines), `useUploader.ts` or `AttachmentsList.vue`; `AttachField` and `TextEditorInput` work on develop's v1 transport.
- Cut: `Fields/templateLanguage.ts` (132 lines, the `template:` Code field as Vue) and the call to it in `CodeEditorField.vue:222`, plus `TemplateNamesKey`/`CodeErrorsKey`. This is desk-only (names come from `main.ts:116`) and is the only reason for four new peers (below). `codeErrorMarks.ts` (32) is generic and can stay, but then `CodeErrorsKey` and `CodeError` need a home outside `api/envelope`.

Tests and stories (`attachField`, `colorField`, `colorReadView`, `colorTrigger`, `codeErrorMarks`, `fieldtypeToLanguage`, `geolocationField`, `geolocationSummary`, `jsonCommit`, `markdownEditorField`, `textEditorField`, `ColorField.story`, `TextEditor.story`): drop `templateLanguage*.test.ts` with the cut.

### 1c. Pickers (+857 / -122)

Reference commits: `eb342566be`, `9842fe74ee`, `7379ba4fd5` (Create from Link / TableMultiSelect), `12e678238d` (Link opens the record), `6fd84b496e` (mark before a Link value), `ab3bbb1b8a`, `af1fd439f3` (Link searches on open), `05423dbe7c`, `6f2ff430de` (titles), `4f6d50bf32`.


| File | + | - |
|---|---|---|
| `Fields/DataOpenLink.vue` | 27 | 0 |
| `Fields/DynamicLinkField.vue` | 57 | 4 |
| `Fields/LinkField.vue` | 78 | 8 |
| `Fields/LinkMark.vue` | 58 | 0 |
| `Fields/LinkValue.vue` | 44 | 0 |
| `Fields/TableMultiSelectField.vue` | 63 | 9 |
| `Fields/useLinkCreate.ts` | 93 | 0 |
| `Fields/useLinkMark.ts` | 43 | 0 |
| `Fields/useRecordLink.ts` | 30 | 0 |
| `Link/Link.vue` | 117 | 43 |
| `Link/fittedPlaceholder.ts` | 47 | 0 |
| `Link/index.ts` | 2 | 0 |
| `Link/types.ts` | 10 | 1 |
| `TableMultiSelect/SelectedChip.vue` | 45 | 0 |
| `TableMultiSelect/TableMultiSelect.vue` | 76 | 50 |
| `TableMultiSelect/index.ts` | 2 | 0 |
| `TableMultiSelect/types.ts` | 16 | 7 |
| `utils/equalityValues.ts` | 28 | 0 |
| `utils/naming.ts` | 21 | 0 |


Plus `utils/equalityValues.ts` (28, new) and `utils/naming.ts` (21, new), both imported only by `useLinkCreate.ts`. Take.

Not "take", hand merge (all because of the network seam):

- `Link/Link.vue` and `TableMultiSelect/TableMultiSelect.vue`: desk-v2 replaced `createResource({ url: "frappe.desk.search.search_link", resourceFetcher: frappeRequest })` (develop `Link.vue:107`, `TableMultiSelect.vue:109`) by `useLinkSearch` (`Link.vue:147`, `TableMultiSelect.vue:123`), which calls `searchDocuments` -> `GET /api/v2/doctype/<dt>/search`. Develop's `frappe/api/v2.py` has no such rule (desk-v2 `v2.py:274` adds it). Options: (a) rewrite `composables/useLinkSearch.ts` (59 lines) over `search_link` and keep both components' new call sites; (b) first land the v2 route as a backend PR. The component changes (panel prop, `href`/`redirect`, `fresh` search, fitted placeholder, Create footer) do not depend on the choice. Recommend (a); the rewrite is about 60 lines and removes the dependence on `api/index.ts`.
- `Fields/useLinkMark.ts` calls `getDocumentFields` (list route with `fields` and `filters`); `useLinkCreate.ts` calls `useDoctypeMeta`. On develop use `frappe.client.get_value` for the mark (as `resolveCurrency` does today) and develop's `getdoctype`-based `useDoctypeMeta`, with its `DoctypeMeta` type widened.
- `RawMetaField.link_mark`, `link_title`, `hide_days`, `hide_seconds`, `columns`, `max_height`, `placeholder` are sent by desk-v2's backend meta endpoint (`/api/v2/doctype/<dt>/meta`). On develop's `getdoctype` the keys are absent and the matching features stay inert; that is safe, not breaking.

Tests and stories: `linkMark`, `linkOption`, `linkRedirect`, `linkSearch`, `fittedPlaceholder`, `pickerFields`, `recordLink`, `selectedChip`, `tableMultiSelectFilters`, `tableMultiSelectTitles`, `RecordLink.story`. `linkSearch.test.ts` and `recordLink.test.ts` mock the wrapper and need the rewrite.

### 1d. Side panel rows that draw the registry's control

What exists:

- Develop `SidePanel/SidePanelField.vue` (86 lines) is a shell: a 130px label column with tooltip and required mark, `FieldBox`, an open arrow (`href`, `external`, `RecordAnchor`), an `#actions` slot, and the control in the default slot. `SidePanelSection.vue` (62) is the sticky header and body (`cd7499923e` keeps closed rows mounted). CRM's `SidePanelLayout.vue:49` draws its own type switch inside the default slot.
- Desk v2 `frontend/src/pages/record/panel/PanelField.vue` (647 lines, 48 commits since the base) is the whole row: open/close state machine (rest view vs editor), one tab stop per row, typed-key capture, Esc cancel, caret placement from the click (`openAtClick.ts`, 36), summary read views, chips for Table MultiSelect, password dots, image preview, record-link and mailto arrows, field actions, error text, `ui.component`/`ui.ownBox` script controls, label tip. Desk's `PanelLabel.vue` (130) and `PanelLabelTip.vue` do the label.

What moves, as one new PR:

- A kit component in `SidePanel/` (suggest `SidePanelFieldRow.vue`, about 450 lines) that renders develop's `SidePanelField` shell and puts into its slot the rest view or `resolveField(fieldtype)`'s control with `panel`, `errorId`, `openPicker`, `record` props (these props arrive in 1a-1c). Plus a composable for the open/commit/cancel/typed-keys logic (about 200 lines of the 647) so CRM's adapter can reuse it with its own save.
- Move with it: `openAtClick.ts` (36), `ownRecordPrefix.ts` (23), both pure, desk tests `openAtClick.test.ts` (38), `ownRecordPrefix.test.ts` (44).
- Desk-only parts to turn into props, not carry: `PanelContextKey` (`doctype`, `docname`, `onDetails`: becomes `record` and a `summaryOpensDetails(fieldname)` callback), `PanelFieldsKey` (the "Image row hides when the panel already draws its Attach Image" rule: a `hidden` prop), `@/i18n` (`translate` from the kit), `ImagePreview.vue` (16 lines, move), `PanelLabel` tip (the shell's tooltip covers truncation but not the description tip or the touch popover: decide whether to extend the shell), and `action.act === "shell.email"` at `PanelField.vue:436` (develop's `FieldAction` has no `act`: replace with a `suppressMailto` flag or let the host return a marker).
- Develop's shell leaves out: the sr-only description link, the error line under the box (`line-clamp-2 text-ink-red-6`), the bare `ownBox` mode, and the focus/pressed handling. These belong on the row component, or the shell grows props: one-way door, owner's call (new `@framework/ui` prop on an exported component).
- Tests that come: the desk tests of the row are `panelField*.test.ts`, `panelInPlace`, `panelPlaceholder`, `panelColor`, `panelDataOptions`, `openAtClick`, `ownRecordPrefix`: 2,084 lines in `frontend/src/pages/record/panel/tests`, written against desk's mount helpers; they need re-hosting under `ui/src/components/SidePanel/tests`. Registry-side panel tests (`Fields/tests/panelControls.test.ts`, 119) go with 1a.

Size: about 450 + 100 for helpers, so the PR is about 560 new lines before tests; if the tests are ported it stays under 2,000 code lines.

## Slice 2: FormLayout pipeline (+480 / -94)

Files other than the 1a helpers (`formatDefaults`, `formatNumber`, `displayValue`, `emptyValue`, `useFieldDisplay`, `types`, `newRowValues`, `pickSiblingValue`, `useChildRowModel`):


| File | + | - |
|---|---|---|
| `FormLayout/FieldLabelAfter.ts` | 10 | 0 |
| `FormLayout/FormLayout.vue` | 100 | 6 |
| `FormLayout/FormLayoutColumn.vue` | 6 | 2 |
| `FormLayout/FormLayoutField.vue` | 49 | 6 |
| `FormLayout/FormLayoutSection.vue` | 34 | 7 |
| `FormLayout/buildLayoutFromMeta.ts` | 18 | 7 |
| `FormLayout/dependsOn.ts` | 33 | 6 |
| `FormLayout/index.ts` | 21 | 3 |
| `FormLayout/linkFilters.ts` | 65 | 0 |
| `FormLayout/noValueFields.ts` | 40 | 0 |
| `FormLayout/resolveCurrency.ts` | 54 | 35 |
| `FormLayout/resolveLayout.ts` | 45 | 17 |
| `FormLayout/tabIdentity.ts` | 5 | 5 |


`resolveCurrency.ts` and `noValueFields.ts` are in this slice (they use the seam cut below, and only desk's `recordPage/` imports `noValueFields`).

- Take desk-v2's file for all except `resolveCurrency.ts`. In `resolveCurrency.ts` keep develop's `createResource`/`frappe.client.get_value` reader behind the same `DocValueReader` seam; desk-v2's reads `getDocumentFields` and holds records in the data cache (`holdDocument`, `readCachedDocument`).
- Reference commits: `4142893b5b` (parts in a column), `a4112bf6d7` (tabs by identity), `eb3de3c73e` and `2c8159d58f` (link_filters, fetch), `b8bc2352d4` and `4c19f4cdaa` (Starts open if), `15512eb5be` (container properties), `46696ae607` (container labels), `f277e57561`, `7a57bf56fc` (row dialog layout), `2d07758529` (noValueFields).
- Tests and stories: `autofocus`, `commitWiring`, `dependsOn`, `fieldLabelAfter`, `fieldsToLayout`, `labelTranslation`, `linkFilters`, `parts`, `renderPipeline`, `resolveCurrency`, `resolveLayout`, `sectionsModel`, `tabErrorDot`, `tabIdentity`, `tabStrip`, `buildLayoutFromMeta` (+1159/-90 in all), stories `FieldErrors`, `StaticSchema` (2 lines).
- `FormLayout/index.ts` (+21/-3) adds exports only: `FormLayoutField`, `gridColumnWidth`, `DROPPED_FIELDTYPES`, `mapField`, tab helpers, `useFieldDisplay`, `displayValue` family, `warnMissingCommit`, `NO_VALUE`, link filter helpers, `dateTimeFormats`, `NUMBER_FIELDTYPES`. Nothing removed.

## Slice 3: Grid and TableField (+89 / -42)

- `Grid/Grid.vue` (+33/-13) and `Grid/types.ts` (+5/-1): `minWidth` per column, flexible tracks `minmax(min, min fr)` instead of `minmax(128px, 1fr)`, `#description` slot, CSS for `link-value` and `read-value` cells, drops `[data-slot="redirect"]` from the button reset.
- `Fields/TableField.vue` (+51/-28): `cellControl()` picks `ReadOnlyField` for read-only cells, hidden columns are filtered (`override.hidden`), `rowLayout` for the row dialog, `Text Editor` summary cell via `RichText/html`, `discard` on the row channel, `doctype` passed to the row dialog's `FormLayout`.
- The Grid's big features (fast entry, row menu, paste, `cannot_add_rows`, `columns` width) are already on develop: `Grid/tests/fastEntry.test.ts` (365 lines) is identical there. That is why the delta is small.
- Imports it needs from earlier slices: `ReadOnlyField`, `readView`, `gridColumnWidth`, `FieldDescription` (1a), `RichText/html` (1a), `NUMBER_FIELDTYPES` (1a), `resolveFieldConditionals`, `newRowValues` (2).
- Tests: `Grid/tests/cellHandles` (+7), `Fields/tests/tablePaste` (+9), `tableRowLimits` (+25), `rowEditDialog` (+1), `rowDialogLayout` (+161, new), `tableCellOneLine` (identical). Take.

## Breaking changes for develop's current users

Consumers checked (`grep -rn "@framework/ui"` in each): Studio imports `Link` (3 files), `FormLayout`, `Grid`, `TableMultiSelect` only through its build registry (`studio/frontend/src/scripts/build.js:46-60`, `runtime/utils/constants.js:90-110`) and `Link.vue` directly (`ResourceDialog.vue:225`, `Filters.vue:105`, `ComponentEvents.vue:159`); Helpdesk `NewTicketForm.vue:88` (`FormLayout`, `evaluateDependsOn`) and `desk/src/...` (`Link` in 7 files, `getFieldComponent` in `BulkEditModal.vue:39`); WhatsApp `AccountForm.vue:4` and `TemplateForm.vue:4` (`CommitKey`, `FormLayout`, `NO_COMMIT`), `AppendActionsTable.vue:4-5` (`Grid`, `Link`); CRM `SidePanelLayout.vue:404` (`SidePanelField`, `SidePanelSection`) and Filter imports (`@framework/ui/components/Filter`, `.../Filter/operators`, `.../valueControl`, `.../valueControlComponents`, `.../QuickFilter`) in `genericListView.js`, `GenericListControls.vue`, `PhoneFilterSheet.vue`.

Filter, QuickFilter, ColumnSettings and Fields are linked: Filter's value controls come from `Fields/`. desk-v2's `Filter/*` changes are outside this ticket's folders; the controls it uses (`getFieldComponent`, `valueControlComponents`) get the new behaviour from 1a-1c.

| Slice | Change | Studio | Helpdesk | WhatsApp | CRM |
|---|---|---|---|---|---|
| all | `FieldActionButtons`/`FieldActions` clash | none | none | none | none today; develop's wins |
| 1a | Date, Datetime, Time controls show the user's format (`dateTimeFormats()`, fallback `dd-mm-yyyy`/`HH:mm:ss` when `window.sysdefaults` lacks it) instead of frappe-ui picker defaults | n/a | `getFieldComponent` bulk edit changes look | no date fields | Filter value controls and Details dates change look; verify `window.sysdefaults` is set on a CRM page |
| 1a | `NumberField` rewritten on `resolvePrecision` and `parseText`; Long Int moves onto the number control; `Fold`, `Attachment Gallery` dropped from forms (`9742608fcd`) | none | none | none | Filter value control for Int/Float changes |
| 1a | New optional props only on controls (`panel`, `errorId`, `openPicker`, `record`, `maxHeight`, `hideDays`, `gridColumns`, `linkMark`, `choices`, `linkFilters`) | none | none | none | none |
| 1b | Text Editor and Markdown Editor get real controls (Markdown was a Code editor). Text Editor needs `@tiptap/core` and `frappe-ui/editor` at runtime | Studio's `frappe-ui` is 1.1.0, ok | desk is on `1.0.0-rc.1`: check `frappe-ui/editor` exists | `>=1.0.0-rc.2` | frappe-ui 1.2.0, `@tiptap/core` present |
| 1b | `lang-javascript` becomes a non-optional peer in desk-v2's `ui/package.json`; do not take that line | Studio builds with the stand-in plugin only | helpdesk has the vite plugin (`vite.config.*:1,45`) | no | CRM aliases `@framework/ui` to `ui/src` and does not run the plugin, so a stand-in does not exist for CRM; keep `lang-javascript` optional |
| 1c | `Link`: `redirectable` deprecated in favour of `href` (kept: `Link/types.ts` "Kept for Studio apps"); the arrow now shows only with an `href`; new props `panel`; `search`/`focus` exposed; the Create option is always the last row | Studio's three uses pass only `doctype`, `modelValue`, `filters`, `label`, `required`, `placeholder`: unaffected | `TicketDetailsTab.vue:390` depends on Link rendering a `[role=combobox]` input: unchanged | `AppendActionsTable.vue` passes `filters`, `model-value`: unaffected | none |
| 1c | `Link` and `TableMultiSelect` search backend (only if "take" is chosen over the rewrite): `/api/v2/doctype/<dt>/search` is missing on develop, so every Link in every app returns nothing | breaks | breaks | breaks | breaks |
| 1c | `TableMultiSelect`: new `panel`, `titles` props, `create` and `description` slots, `TableMultiSelectExposed` type | `json_types/frameworkui/TableMultiSelect.json` is generated from `types.ts` (`tsToJSONGenerator.ts:49`): regenerate | none | none | none |
| 2 | `FormLayoutField` draws `ReadOnlyField` for any read-only field whose fieldtype has no own read view (`Fields/readView.ts`): a disabled input becomes formatted text | no `FormLayout` use besides registry | `NewTicketForm` sets `readOnly` from `row.read_only`/`disabled` (`:381`): look changes | `TemplateForm` sets `readOnly: !isNew` (`templateLayout.ts:77`) and all fields read-only for a sent template (`:202`): look changes | none yet (CRM's Details does not use FormLayout) |
| 2 | Tabs use frappe-ui's value API plus `#tab-label`/`#tab-suffix` slots (`a4112bf6d7`) | `FormLayout.json` regenerates (new props `autofocus`, `doctype`) | `desk` on frappe-ui `1.0.0-rc.1` may lack the Tabs value API: raise the pin or tabs stay inactive | `>=1.0.0-rc.2`: same question | 1.2.0 ok |
| 2 | `evaluateDependsOn` scope gains `in_list` and `cint`; adds `evaluateValue` export | none | `evaluateDependsOn(row.depends_on, model)` (`:296`, `:305`) keeps its signature | none | none |
| 2 | `FormLayout` adds optional `doctype`, `autofocus` props, `label-after` and `tab-label` slots; no prop removed | none | none | none | none |
| 3 | `Grid` flexible columns `minmax(min, min fr)`; `minWidth` per column (default 128) | none (Studio has its own `Grid.vue`) | none | `AppendActionsTable` columns have no `minWidth`: equal share as before except `width: 120` columns, which stay fixed | none |
| 1d | New component; no change to `SidePanelField`/`SidePanelSection` unless the shell grows props | none | none | none | CRM's `SidePanelLayout.vue` keeps working; new props on the shell are optional |

No export is removed by any slice if `ui/src/index.ts` and `Fields/index.ts` are merged by hand as above. Exports added by desk-v2 that are not kit (session, data cache, `usePagedList`, `/api/v2` helpers) must not be added.

### New peers

`git diff origin/develop 18ab622292 -- ui/package.json` adds these peers (and no `dependencies`):

| Peer | Used by | Needed by which slice | Recommendation |
|---|---|---|---|
| `frappe-ui >=1.1.0` (was `>=1.0.2`) | Tabs value API and tab slots in `FormLayout.vue` | slice 2 | owner: pins can break Frappe Cloud; Studio 1.1.0 and CRM 1.2.0 are fine, Helpdesk `desk` is `1.0.0-rc.1` |
| `@tiptap/core ^3.26.0`, `reka-ui ^2.9.6` | already imported on develop without a declaration (`Composer/types.ts`, `FormLayoutSection.vue`) | none new | declaring them is bookkeeping, not a new runtime dependency |
| `lowlight ^3.3.0` | `RichText/highlighter.ts`, loaded lazily by `RichTextView` | 1b | already in CRM's `frontend/yarn.lock` (transitive); owner to confirm as a peer |
| `@codemirror/lang-vue ^0.1.3`, `@codemirror/autocomplete`, `@codemirror/language`, `@lezer/common` | only `Fields/templateLanguage.ts` (the `template:` Code field) | none if it is cut | recommend cut. `lang-vue` is absent from CRM's lockfile and the others only appear transitively; Studio's build fails on the named imports of an uninstalled optional peer (`8122ce2033`) |
| `@codemirror/lang-javascript` moves from optional to required | `templateLanguage.ts`, `CodeEditorField` | none if cut | keep it optional |

`ui/vite/index.js` (+18 in desk-v2) adds stand-ins for a missing `lang-vue`/`lang-javascript`; it is only useful if the template language ships and only for hosts that run `@framework/ui/vite` (Studio, Helpdesk; not CRM, which uses an alias in `frontend/vite.config.js:72`). CRM must also list any direct `ui/package.json` dependency in its own package.json (`vite.config.js:87-91`); none is added.

## Desk-only couplings

Injection keys exported by `ui/src` and provided by desk's frontend (`grep "provide(" frontend/src`):

| Key | Provided at | Kit's use | Required? |
|---|---|---|---|
| `TemplateNamesKey` | `frontend/src/main.ts:116` | `CodeEditorField.vue:199` | optional (`inject(..., null)`); cut with `templateLanguage` |
| `CreateRecordKey` | `main.ts:117` (null in dialogs: `CreateDialog.vue:96`, `previewRefusals.ts:13`) | `useLinkCreate.ts:32` | optional |
| `RecordLinkKey` | `main.ts:118` (null in dialogs) | `useRecordLink.ts:16` | optional |
| `FieldActionsKey` | `main.ts:119` | `TextField.vue:64`, `FieldActionButtons` | optional; develop's contract |
| `UploadLimitsKey` | `main.ts:112` | `FileUpload` (not this slice) | optional |
| `UploadTransportKey` | `doctypeEditor/previewRefusals.ts:10` | `TextEditorInput.vue:162` | optional |
| `LinkTitlesKey`, `LinkMarksKey`, `CodeErrorsKey`, `ControlPageKey` | `pages/Record.vue:429-433`; `LinkTitlesKey` also `list/ListView.vue:259` | `LinkField`, `DynamicLinkField`, `TableMultiSelectField`, `useFieldDisplay`, `useLinkMark`, `CodeEditorField`, `FormLayoutField` | optional; the host fills them |
| `CommitKey` | `pages/record/recordCommits.ts:8` (`NO_COMMIT` in dialogs) | `FormLayoutField.vue:53`, `TableField.vue:158`, `useChildRowModel.ts:43`, `FormLayout.vue:233` (`warnMissingCommit`) | optional with a DEV warning; develop already has `warnMissingCommit` |
| `DocKey`, `UpdateKey`, `ResolveFieldKey`, `HasTabsKey`, `AutofocusKey`, `LabelContextKey` | provided by `FormLayout.vue:235-240` itself (desk's panel provides them again at `PanelLayout.vue:165-167`) | `!` required in `FormLayoutField.vue:51-54` | none to cut |
| `FieldErrorsKey` | dialogs and `SettingsBlockRows.vue:68` | optional | optional |

So no key must be provided for the kit to render; every desk-only provider is optional. The panel-only keys `PanelContextKey` and `PanelFieldsKey` live in desk (`frontend/src/pages/record/panel/context.ts`, not in `ui/`) and are the ones 1d has to replace.

Imports that reach outside the kit folders (all in `ui/src`, none to `frontend/` or `@/`):

- `../../api` and `../../api/envelope`: `Fields/useLinkMark.ts:2`, `FormLayout/resolveCurrency.ts:3`, `Fields/types.ts:6`, `Fields/codeErrorMarks.ts:5` (types only). Wrapper: `api/index.ts` (711), `request.ts` (137), `envelope.ts` (132), `upload.ts` (238), `feed.ts` (61).
- `../../cache`: `FormLayout/resolveCurrency.ts:4` (`holdDocument`, `readCachedDocument`). Cache: 1.0k lines in 9 files. Do not take.
- `../../composables/useSession`: `FormLayout/formatDefaults.ts:6` (97 lines; imports `api` and `cache` itself). Cut, as above.
- `../../composables/useDoctypeMeta`: `Fields/useLinkCreate.ts:5-6`. Develop's version works if its type is widened.
- `../../composables/useLinkSearch`: `Link/Link.vue:101`, `TableMultiSelect/TableMultiSelect.vue:97`, `Link/index.ts:4-5`. Imports `searchDocuments` from `../api`.
- Neutral and safe to take: `utils/translate`, `utils/sanitize`, `utils/scopedRegistry` (unchanged), `utils/equalityValues`, `utils/naming`, `components/RichText/*`, `components/FileUpload/types` (additive).
- Anything in `ui/src` that imports outside `ui/`: only `components/Phone/utils.ts:1-2` (`frappe/geo/country_info.json`, `frappe/public/js/frappe/utils/country_flag_url.js`), the same on develop; not in the kit.
- Globals read: `window.sysdefaults` only (`formatDefaults.ts`), as on develop.

## Conflicts with develop's own changes

Develop commits since the base in the kit area: `6a49bed6e0` (side panel kit, #48648), `cd7499923e` (closed section keeps rows mounted), `de47a31e3e`..`68400fb77e` (field actions, #48800/#48804), `d0eea65a81`/`e604d31982`/`f826437e41` (not kit). Overlap with desk-v2:

| File | Develop | desk-v2 | Verdict |
|---|---|---|---|
| `Fields/types.ts` | field action types (+45) | rewrote that block | real conflict, resolved in the table above |
| `Fields/index.ts` | +3 (FieldBox) then +5 (actions) | +28 | textual conflict; both sets of lines stay minus duplicates (`FieldBox` and `FieldActionButtons` are exported by both) |
| `Fields/FieldActionButtons.vue` vs `FieldActions.vue` | `unavailable`, `Tooltip`, `ActionMenu` (BottomSheet on phones) | `act`, `Dropdown` | different files, same export name; keep develop's. desk-v2's `act` is read by `PanelField.vue:436` only |
| `Fields/FieldBox.vue`, `fieldBox.ts`, `Link/RecordAnchor.vue` | added | same content | no conflict |
| `Link/index.ts` | +1 | +3 | trivial |
| `ui/src/index.ts` | +1 (SidePanel) | removes it | do not take desk-v2's |
| `ui/package.json` | 3 exports | ~25 exports, peers | hand merge |
| `composables/useDoctypeMeta.ts` | `subject_field` | removes it, rewrites | keep develop's |
| `composables/usePhone.ts`, `components/ActionMenu/*`, `SidePanel/*`, `Composer/RecordEmail/*` | develop only | absent | keep; `ActionMenu` is why develop's `FieldActionButtons` imports `../ActionMenu/ActionMenu.vue` |
| `SidePanelSection.vue` (`cd7499923e`) | `v-show` | absent | no conflict |

Everything else in `Fields/`, `FormLayout/`, `Grid/`, `Link/`, `TableMultiSelect/` is unchanged on develop since the base, so "take the desk-v2 file" produces no textual conflict.

## fields.focus and table.column

Both live in desk's `frontend/`, not in `ui/`.

### `fields.focus`

- Script API: `PageFields.focus(fieldname)` (`frontend/src/recordPage/types.ts:298`), installed at `fields.ts:121-122` and wired in `createRecordPage.ts:586-638` (`focusField`, `canFocus`, `deliverFocus`). It refuses unknown, hidden and `<table>.<column>` names (`createRecordPage.ts:606`: "a table column has a cell per row, not a place of its own"). It waits for a replay through `engine.heldActs`. The host does the landing: `host.focusField(fieldname, cursor)` where `cursor = !read_only`.
- The host callbacks: `pages/Record.vue:927` and `focusOnDetails` (`Record.vue:1122`), `pages/record/UnsavedRecord.vue:298`, `pages/recordDialog/RecordDialog.vue:261`, all calling `landOnField` (`pages/record/landOnField.ts:19-37`).
- `landOnField`: finds the tab with `identifyTabs(layout)` (kit, `FormLayout/tabIdentity.ts`), asks the host to show it (`tabsHost.showDetails`), then polls up to 10 frames for `.field[data-fieldname="<name>"]`, calls `scrollIntoView`, and with a cursor calls the kit's `focusField(cell)` (`Fields/focusField.ts`, 30 lines: first `contenteditable`, input, textarea, select or button; waits with a `MutationObserver` for a lazy control).
- The side panel does the same inside a row: `PanelField.vue:641` calls `focusField(cell.value)` on open; a summary row's `expand` emits to `Record.vue:1130` which calls `page.fields.focus`.
- What the kit already exposes for it: `focusField`, `identifyTabs`, the `.field[data-fieldname]` markup of `FormLayoutField.vue:5`, and `AutofocusKey`/`FormLayout`'s `autofocus` prop (first editable field, for dialogs). `focusField` and `identifyTabs` are in desk-v2's `Fields/index.ts` and `FormLayout/index.ts` exports and are not on develop yet (develop's `Fields/index.ts` has no `focusField` export).
- Not in the kit: tab switching (`showTab`), polling, `scrollIntoView`, first-marked-error landing (`landOnFirstMarked`). No grid cell focus exists: `data-fieldname` on grid cells is `Grid.vue:142` (`col.fieldname`), without a row key, and `fields.focus` refuses columns by design.

### Per-column (`table.column`) overrides

- Store and vocabulary: `PageFields` doc comment at `recordPage/types.ts:285-288` ("a table's column by `<table>.<column>`"). `Fields.fold()` (`fields.ts:216-227`) builds one `FieldPatch` per name; `splitName` (`fields.ts:274-279`) splits on the first dot; `raw()` (`:229-234`) finds the child field via `childFieldsOf` (`host.childFields(options)`). `hide` and `show` on a column are refused with a warning (`refuseColumn`, `:248-253`): "a table column; row.<verb> in its row handler is the verb". `update` is accepted.
- Applying it to the kit's nodes: `recordPage/formLayoutSource/fieldPatch.ts`. `FieldPatch = { meta?, override?, ui? }` (`:7-36`), `applyFieldPatch(node, patch)` (`:38-47`), `columnPatches(overrides, table)` (`:50-58`, filters keys starting with `<table>.`), `applyColumnPatches(node, patches)` (`:61-70`, maps `node.childFields` for the grid columns and `node.childLayout` for the row dialog). `joinLayout.ts:111-116` runs it per Table field; `withRowLayout` (`:121-130`) and `rowLayoutOf` (`:133-157`) pass the same column patches into each per-row dialog layout (`overrides: Object.fromEntries(options.columns)`).
- Reading it back: `resolveColumn` (`fields.ts:286-294`) resolves a column with its `depends_on` family removed (a column's conditions resolve per row).
- Event side: `CommitChannel` rows (`Fields/types.ts:249-269`, `commit(fieldname, value, row?: RowAddress)`, `rowChanged(row, change)`, `discard`), provided per cell by `TableField.vue:165-171` (`rowChannel`, which only forwards when a row is open). Desk's `recordCommits.ts:8-26` and `recordPage/childRowRuns.ts` dispatch the table's `<table>.<column>` handler with the row.
- Per-row state kit already has: `FieldError` keys per cell (`fieldErrorKey({parentfield, key, fieldname})`, `Fields/types.ts:217-221`, drawn in `TableField.vue:175-182`), `cannot_add_rows`/`cannot_delete_rows` (`FieldMeta.cannotAddRows`), `RowAddress`, `identify`/`rowKey`/`copyRow` (`Fields/rowIdentity.ts`, 62 lines, same on develop).
- So the kit side of a column override is just `FieldNode.meta/override/ui` on `childFields`/`childLayout`. The kit has no notion of "column override"; all keys and merging are the host's (`fieldPatch.ts`, about 90 lines). If #3806 wants the kit to export it, the candidates are `applyFieldPatch`, `columnPatches`, `applyColumnPatches` and the `FieldPatch` type.

### Decisions this leaves to frappe/crm#3806

1. Whether `focusField` and `identifyTabs` are kit exports (they exist, small, pure) or CRM keeps its own landing. Landing (`landOnField`, 37 lines) uses desk's tab host and could be a kit helper with a `showTab` callback, as it is today.
2. Whether `fieldPatch.ts` (`FieldPatch`, `applyFieldPatch`, `columnPatches`, `applyColumnPatches`) moves into `FormLayout/` so every app's adapter builds column overrides the same way.
3. A grid cell has no row-addressed focus, and `fields.focus("table.column")` is refused: if CRM's engine wants `row.focus(column)`, the Grid needs a `data-row-key` on cells (cells carry `data-fieldname` only; rows carry row data attributes from `c697cffb33`) and a `focusCell(rowKey, fieldname)` export (`Grid/cellNavigation.ts`, 100 lines, already has the movement logic).
4. `onChange` with the row, `onRowAdd`/`onRowRemove`: `CommitChannel` already carries `row` and `rowChanged(row, "add" | "remove")`; the kit needs no change for them.
5. `ownBox`, `ui.props`, `ui.on` (script-chosen control and listeners, `FieldUI` in `FormLayout/types.ts:33-52`) are in desk-v2's types (`ownBox` +2) and `compose` merges handlers, so a CRM adapter can map script control hooks onto them.

## Open owner calls found while researching

- Network seam for Link and TableMultiSelect: rewrite `useLinkSearch` over `search_link` (recommended) or land the v2 search route first.
- `template:` Code field and its four peers: cut (recommended) or ship.
- `frappe-ui` pin `>=1.1.0`: needed from slice 2 (Tabs value API); Helpdesk's `desk` is on `1.0.0-rc.1`.
- Whether the side panel shell (`SidePanelField`) grows props for description, error line and own-box, or the new row component wraps it.
- Date display default when `window.sysdefaults.date_format` is unset (`dd-mm-yyyy`).

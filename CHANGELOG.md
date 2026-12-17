# Spearfish Platform Changelog

Release notes for the Spearfish platform. Entries are summarized at the product level;
internal details are omitted.

## 2026-12-16
- Changed the platform's built-in inbox item types to one per category: Alert, Decision review, Action request and Task complete. Existing items of the former, more specific types now belong to your workspace's own item types, with their history and links kept; new alerts default to the Alert type.
- Added inbox type help in Spearfish Copilot: it can look up your inbox item types and message templates, preview a template, and save, activate, roll back, retire or delete template versions once you confirm.
- Web app: Improved version management on the Inbox Types pages: discarding a draft now deletes it, a retired version can be rolled back to, and a change to a version someone else edited since you opened it is refused with a notice.
- Web app: Added icons for the new Action request and Task complete inbox types; items that moved to your workspace's own types still open their evaluation or transcript.

## 2026-12-15
- Fixed Claude sometimes asking you to confirm a Spearfish Copilot action with a form while also showing the action's confirmation card, which left the card's Confirm button not working; Claude now asks you to press Confirm on the card.

## 2026-12-14
- Improved reliability of importing and rebuilding large volumes of integration data.
- Fixed contacts from a contact center skill excluded from a connection reappearing after the connection's data was reprocessed.
- Web app: Added creating your workspace's own inbox item types and editing their versions under Administration → Inbox Types: set a type's label, category, severity rules, response time targets, outcomes and template fields, then activate or retire a version.
- Web app: Fixed people pickers for reassigning, assigning and escalating inbox items and for alert and subscription recipients listing only the first 100 users; they now search everyone in your workspace as you type, and Reassign and Assign open a dialog with a paged list of people.
- Web app: Fixed the inbox's Team workload list leaving out assignees with active work in larger workspaces.

## 2026-12-13
- Improved reliability of reprocessing large volumes of data.
- Fixed placements in attribution and conversion credit data not always matching the placement list because of differences in letter case.
- Fixed deleting a dashboard query, vocabulary or decision document that is still in use occasionally returning a general error instead of saying it is in use.
- Web app: Added Inbox Types pages under Administration: see your workspace's inbox item types, edit their message templates with a live preview, and tune a platform type's severity, response time targets and outcomes for your workspace.
- Web app: Fixed submitting a manual evaluation before the interaction had finished loading failing with an error; Submit now waits until the interaction's agent is known.

## 2026-12-12
- Added workspace inbox settings through the API: a workspace can define its own inbox item types, give a platform item type its own name, and adjust a platform type's default severity, ranking, attention threshold, response time targets and dispositions for itself.
- Added links on inbox items to the related interaction, transcript or evaluation, and to the matching record in supported apps such as HubSpot and CallRail.
- Renamed the Claude connector to Spearfish Copilot.
- Strengthened protection of sensitive personal attributes such as date of birth, gender, disability and military status: they are now withheld from data views and queries unless access to them is explicitly allowed.
- Fixed reprocessing of contact center data occasionally creating duplicate records.
- Web app: Improved the inbox: its type filters and labels follow your workspace's item types, including alert and feedback items, Needs attention follows each type's own severity and response time rules, and an item's details show its links.
- Web app: Updated the description shown in link previews of the app to "Spearfish Contextual Intelligence Platform".

## 2026-12-10
- Added automatic connection for Claude Team and Enterprise organizations: once your Claude organization and your Spearfish workspace are set to trust each other, existing members can use the Spearfish connector in Claude without signing in one by one. ([details](details/2026-12-10-claude-auto-connect.md))
- Improved the Claude connector: it now shows the Spearfish icon and description, and a connector sign-in stays valid for up to 90 days while it is in use, ending sooner when you change your password or two-factor settings.
- Improved process step evidence checks: script lines that can never be heard on a call are marked not observable instead of being judged.
- Fixed cancelling a workflow run so that a step already in progress is told to stop.
- Strengthened protection of account sign-in and of sign-in credentials.
- Web app: Fixed a cancelled workflow run not always showing the Run cancelled notice and its reason.

## 2026-12-09
- Added a recommended "Spearfish key" option for Anthropic, OpenAI and Deepgram connections, with nothing to enter; your own key remains an option, and switching to the Spearfish key removes any key you had stored.
- Added integration tools to the Claude connector: Claude and other connected AI apps can list the available integrations, read each one's setup guide, check and test your connections, and list a connection's setting choices, without ever showing stored credentials.
- Improved the copilot so that a question that reaches its research limit ends with a summary of what it found and any clarifying questions, instead of no reply.
- Improved dashboard filters: a filter whose list of choices points at data that does not exist is refused when the view is saved, and an existing one reports a clear error instead of a general failure.
- Fixed a custom data-model attribute or value set name that is too long causing an error instead of a message naming the field.
- Web app: Added choosing which data-model entity a signal describes, a Classification answer type in which the AI selects one option from a list, attribute IDs generated from the signal's name, and Attribute of, Answer and Entity columns and filters on the signals list. ([details](details/2026-12-09-signals-as-data-model-attributes.md))
- Web app: Simplified workflow run statuses to running, waiting, succeeded, failed and cancelled; failed runs can be filtered as partial failure, interrupted or timed out, and bookmarked filters using the old names still work.
- Web app: Fixed the Configure Authentication dialog on a connection's page showing no sign-in methods, a sign-in button instead of a key field, or no key field for some integrations.
- Web app: Fixed a brief error page after an update to the app; an open tab now reloads onto the new version instead.

## 2026-12-08
- Added setting a dashboard workspace to active, disabled or onboarding from Claude and other connected AI apps through the Claude connector; the change is planned first and runs only after you confirm it.
- Improved confirming changes from Claude and other connected AI apps: when the app does not show the confirmation card, the Claude connector asks with a form instead, and a change confirmed both ways runs only once.
- Web app: Redesigned the ruleset page into Input, Rules, Tests, Output and History tabs, with a Used by column and filter for inputs, decisions that fold and switch between plain words and a table, a failing-tests filter, and every contract output shown with what produces it.
- Web app: Added links from each credited touch in conversion credit reviews to its transcript, plus a recording link for call-tracking touches.
- Web app: Improved copilot walkthroughs in the dashboard, QA form, signal and ruleset editors: the copilot can point at their main tabs and buttons and open tabs and menus for you, while anything that saves, publishes, deletes or runs is only highlighted for you to press, and greyed-out buttons are no longer offered.
- Web app: Improved dialogs and confirmations to open beside the copilot, so you can keep talking to it while one is open.
- Web app: Fixed the copilot not learning that one of its on-screen actions had failed; it now sees the failure on its next turn and can correct it.
- Web app: Applied security updates.

## 2026-12-06
- Added inbox reviews of whether an interaction counts in your reported numbers; the reviewer's answer corrects the decision on the next update.
- Improved placement and conversion credit reviews in the inbox to name placements and show each credited touch's channel, date, talk time and, where available, recording link.
- Added a link from conversion credit reviews to the contact in HubSpot.
- Improved the Claude connector's ruleset tools: it can list decision contracts, and its plans for activating or retiring a ruleset, drafting one, or deleting a reference set now show what uses or depends on them.
- Improved the in-app copilot to walk you through a task on screen, one highlighted step at a time, instead of listing numbered steps.
- Fixed archiving a signal, or clearing its allowed answers, removing a value set a ruleset still uses, which made the ruleset's next save fail.
- Improved data imports from NICE CXone, HubSpot, VisionLink, CallRail and RingCentral: long backfills resume where they stopped, a provider that stops responding no longer stalls an import, and an incomplete import is reported as partial instead of silently missing records.
- Fixed VisionLink imports that stopped part-way, and VisionLink backfills, skipping records.

## 2026-12-04
- Added reading and editing your data model from Claude and other connected AI apps through the Claude connector, covering entities and attributes, your own value sets, your wording for terms, categories and reference sets; every change is planned first and runs only after you confirm it. ([details](details/2026-12-04-data-model-in-claude-connector.md))
- Improved data model edits so a change based on an out-of-date copy is refused instead of overwriting someone else's change, and values maintained by a published signal can no longer be overwritten by hand.
- Strengthened access control for reading your data model; everyone who could already read signal definitions keeps access.
- Added a new ruleset structure in which each decision and result holds the inputs, lookups, facts and tests it uses, with problems reported where they occur; existing rulesets keep working.
- Added the option for interaction outcome rulesets to leave out a confidence score, and for an existing outcome ruleset to move to this in a new version.
- Fixed a ruleset check suggestion that named a column that does not exist.
- Web app: Updated the ruleset editor for the new ruleset structure: each decision card holds its own inputs, lookups, facts, table and tests, parts can be moved between decisions and results, and tests are grouped by decision.
- Web app: Added an optional formula description to ruleset results, shown in review reasoning.
- Web app: Added a Show retired toggle to the rulesets list; retired rulesets are now hidden until it is turned on.
- Web app: Fixed the signal editor's allowed answers field showing an error instead of the free-text editor for users without data model access.

## 2026-12-03
- Added reviewing and confirming planned changes from Claude and other connected AI apps through the Claude connector, covering workflows and their runs, rulesets, signal definitions, QA form publishing and dashboard publishing; changes to signal definitions, QA forms and dashboard publishing now always ask for confirmation first.
- Added a dashboard layout preview in Claude when the Claude connector reads, drafts or edits a dashboard.
- Added a way for the Claude connector to send you to the web app to enter integration credentials, so credentials never pass through the conversation.
- Improved the Claude connector to list only the tools your access allows and to return structured results from its planning and common read tools.
- Improved starting, submitting and forking workflow runs so a retried request no longer starts a second run.
- Fixed decision review items in the inbox showing a ruleset score as a confidence percentage.
- Fixed the copilot sometimes saying it could not edit a dashboard because it lacked the tools to do so.
- Improved the copilot's explanation when a confirmed change is refused because your access changed.
- Fixed a user's roles failing to load in user management.
- Strengthened protection of sign-in links, account sessions and real-time connections.
- Web app: Added a Data Model page for administrators, with a Business view of domains, entities and attributes in plain terms and a Data view of tables and columns, plus search and shareable links.
- Web app: Improved the table and column browser in the dashboard query editor, with keyboard-accessible column details, clearer column markers and a retry when loading fails.
- Web app: Removed the Signal Config admin page and its subjects, tiers, personas and vocabularies tabs; a signal's allowed answers now offer your shared value sets to reuse.
- Web app: Fixed chart x axes not following the x column's field format, and date-time labels in charts showing inconsistent times.
- Web app: Fixed the dialog closing too early when importing or creating the first workspace.

## 2026-11-30
- Strengthened access controls on tenant administration and account management.
- Web app: Fixed the feedback item dialog's Assignee field showing stray text.

## 2026-11-27
- Maintenance and reliability improvements.

## 2026-11-26
- Added a customer's lifetime value, managed assets and currency, and the reason behind their account status (set from a HubSpot property you choose), to the customer data dashboards can read.
- Added marketing acquisition details to interactions: source, medium, landing page and campaign for CallRail calls and texts and HubSpot form submissions, with the interaction's subject and its from and to parties also available to dashboards.
- Added lifecycle stage events, linked to the same customers as customer data, to the data dashboards can read.
- Improved data deletion so records removed by a deletion request are fully removed from storage.
- Improved the speed of decision runs, which now rewrite only the decisions that changed.
- Strengthened protection of signed-in identity information as requests pass through the platform.
- Web app: Changed the dashboard editor's side panels to group settings into folding sections, with help text behind an info icon that opens on hover or keyboard focus and stays open on a click or tap.
- Web app: Improved the inbox item dialog to keep the decision and your response in view, with Subject, Evidence and Details in collapsible sections, each evidence value explained in a tooltip and dates shown in your time zone.

## 2026-11-25
- Added dashboard chart authoring to the Claude connector: it can create and edit a query's charts and named visualizations, refusing a chart that does not fit before saving, and set a new workspace's currency and date defaults.
- Added ruleset tools to the Claude connector to list the workflows that use a ruleset and to publish a version that moves them onto it.
- Improved Decision review items in the inbox to explain each decision from its data: the ruleset, the rule that decided it, why it was flagged for review and the evidence behind it, including the transcript passages a signal cited.
- Changed a decision's review reason to be optional and, where a ruleset declares it, limited to your own list of review reasons.
- Added the source system's activity type to interactions, filled for HubSpot calls, and the customer's owner and an optional acquired date to HubSpot customer data.
- Changed dashboard queries so they can read the latest version of each row of a table they already have access to.
- Changed the HubSpot integration to build customers only from contacts its contact filter keeps, and improved nightly processing for accounts with many contacts.
- Improved the CallRail integration to collect every available call field (plan-gated ones optionally), re-read recent calls so later changes such as tags, value and lead status are picked up, and optionally collect leads and text thread details.
- Fixed the CallRail integration collecting records from other companies on the same CallRail account when a company was configured.
- Fixed CallRail text conversations missing messages beyond the most recent ones, and HubSpot conversations missing messages that arrived later.
- Fixed CallRail records excluded by a record filter still appearing as empty interactions or in transcripts.
- Fixed dashboards and decisions sometimes showing a conversation's original customer or agent after it had been matched to another.
- Improved the speed of dashboard tiles and decisions that read signal values.
- Fixed copilot requests failing when the assistant spent more than a minute thinking before replying.
- Fixed the Claude connector describing tenant administrators as read-only for some features.
- Fixed dashboard queries being refused when a quoted column name contained certain words, and filters failing on columns whose names contain spaces.
- Fixed the card editor failing to read a query's columns when the query uses optional filter clauses.
- Fixed SQL signals that read other signals' values missing the values written in the same run.
- Web app: Added per-field value formats to dashboards (number, currency, accounting, percentage, scientific, short, duration, date, time, text, link or an Excel format code), set in the card editor's new Fields section and applied wherever the field shows.
- Web app: Added workspace formatting defaults for currency and date style under Workspace settings → General, used wherever a field's own format leaves them unset.
- Web app: Fixed dates in pivot headers and in pie, treemap and funnel labels not following field and workspace formats.
- Web app: Added targets to dashboards: goal lines, per-row goals and ranges on line, bar, area and combo charts, and the difference from a target on number tiles, gauges and tables; existing goal lines and bands on the value axis are now listed as targets.
- Web app: Added conditional formatting rules to dashboards, styling table cells or rows, pivot cells, bars, slices, points, number tiles and gauges by their values, another column or a target; badge columns, sign colours and gauge thresholds are now rules, with badges shown as tinted cells and a gauge's reading taking the colour of its band.
- Web app: Added named visualizations: a query can keep several charts, and the card editor can create, rename, delete and pick one for each card.
- Web app: Changed dashboard filter choices to stay in the page address, so they survive a reload, a shared link and Back after a click-through.
- Web app: Improved dashboard click-throughs to carry your filters and earlier click choices to the page you open, even in another dashboard, set a date filter to a clicked period such as a month, pass several columns of a clicked table row, and link a page to itself; the banner names what you clicked as the card did.
- Web app: Changed dashboard date filters to one control offering All time, rolling windows, whole periods and a custom range, let authors choose which ranges a filter offers, and fixed Reset so it restores every filter.
- Web app: Changed each dashboard page to show only the filters its charts use, on one line with a More filters menu.
- Web app: Added grouped page tabs to dashboards, set up in the View layout panel.
- Web app: Added up to five extra columns to bar, line, area and combo chart tooltips.
- Web app: Changed web addresses in dashboard tables to open as links, optionally with short link text, and a link cell now opens its own link inside a clickable row.
- Web app: Added sorting and paging to dashboard table cards, a saved default sort for tables, and sorting pivot rows by label or by a measure's total.
- Web app: Fixed moving a card in dashboard edit mode: it again moves by dragging anywhere on it, or by its grip on a touch screen.
- Web app: Changed rulesets to show in plain language: each ruleset by its title, its steps with their descriptions and each rule as a sentence, with the logic one click away.
- Web app: Changed rulesets to Edit, Save draft and Publish as QA forms do, with a Used by line listing the workflows that use a ruleset and a Publish that can move them onto the new version; the copilot shows which workflows a publish would move before you confirm.
- Web app: Added a Subject section to inbox items about a transcript or a QA evaluation, with the record's basics, the customer's phone and email and a link to it; Evidence now shows only the transcript turns or QA answer the item cites.
- Web app: Improved Decision review items in the inbox to show where each evidence value comes from, fold technical context away and link to the original record.
- Web app: Fixed the inbox item dialog breaking on evidence with long labels.

## 2026-11-23
- Added conditions on signal values to QA steps, so a step evaluates only the interactions whose latest values match, for example only enrollment calls; a malformed condition is now refused when the workflow is published.
- Improved export bindings so worksheet lines can be matched by a reference set's mapping across several columns; lines whose match is missing or ambiguous are skipped and counted, never guessed.
- Added "some" and "every" expressions to decision documents, and fixed several edge cases in how their expressions compare lists and read dates and large numbers.
- Fixed decision documents that match or attribute records failing when run from a workflow step.
- Web app: Added History previews to dashboards: pick a past version to see it on the dashboard, then go back or restore it, keeping the current version in History.
- Web app: Added one card editor for a dashboard card's query and its chart, with a Query tab to edit and run the SQL, New query from Add card, and Save as a new query when other views use the same query.
- Web app: Added Create alert to a dashboard card's menu and Set as default to a view's menu.
- Web app: Added Undo for 10 seconds after removing a card or deleting a page in dashboard edit mode.
- Web app: Changed dashboard edit mode to move cards by dragging and resize them from their edges or with the arrow keys, with other cards making way.
- Web app: Changed dashboard card heights to finer steps; existing dashboards keep their exact layout.
- Web app: Changed dashboard charts, numbers, gauges, funnels and tables to fit their card's size, shortening or hiding what does not fit with the full text on hover, and set a minimum size for each chart type; Legend, Label angle and Data labels now offer Auto, and charts whose label angle was saved as Level now use Auto.
- Web app: Changed dashboard charts to leave out zero values by default, with a Show zero values switch in the card editor.
- Web app: Fixed number values, card titles, axis titles, pie labels and bar value labels overlapping or running outside their card.
- Web app: Removed the separate dashboards admin area; views, queries, workspace settings and default dashboards are managed on the dashboards themselves, and New workspace and Import workspace are in a + menu.
- Web app: Fixed creating a new dashboard workspace failing; new workspaces always use the built-in query engine.

## 2026-11-22
- Added campaigns: a past time window can be run as a series of shorter slices, one after another, through the API and the copilot.
- Added reference sets whose entries come from an uploaded CSV or Excel file or from a connected spreadsheet, with a version history and rows that cannot be read reported by sheet row.
- Added export bindings, which write the results of a saved query into mapped columns of an Excel worksheet, matched by a key column. ([details](details/2026-11-22-export-bindings.md))
- Added a Decision review item to the inbox for decisions the platform flags for a person to confirm or correct.
- Improved the HubSpot integration so contact lifecycle stages can be built from the change history of a single property.
- Fixed some copilot requests to create QA forms failing with an internal error instead of saying what to correct.
- Web app: Added Reference sets and Export bindings pages under Settings, where administrators can edit, upload, review versions of and manage them.
- Web app: Added Subscriptions and Alerts icons to a dashboard's header, to manage its subscriptions and its alerts without the admin pages.
- Web app: Added a "…" menu to a dashboard with Details, History (with Revert), Duplicate and Delete.
- Web app: Added Views and Queries tabs to a dashboard workspace's home page for people who manage dashboards, listing every view, drafts and deleted views included, with a New view action and the workspace settings.
- Web app: Added a View layout panel to dashboard edit mode for the view's width, auto-refresh and opening page, and moved the view's render mode to its Details, so a static view can be switched back.
- Web app: Added a Filters panel to dashboard edit mode to add, edit, reorder and remove the view's filters, previewed live before you save.
- Web app: Added page management to the page tabs in dashboard edit mode: rename, hide or show, reorder by dragging, and delete; a new page is now part of your unsaved changes.

## 2026-11-21
- Added one-time runs of chosen steps of a workflow or of a past time window, each with a required reason that is recorded with the run, through the API and the copilot.
- Changed the copilot's ruleset tools to work with the new rulesets, so its proposed changes show each edit, the checks and the test results before you confirm them.
- Fixed NICE CXone recording and administration syncs sometimes failing when several ran at the same time.
- Fixed a VisionLink sync step failing, which held back integration health reporting.
- Strengthened permission checks for rerunning a workflow from a later step.
- Strengthened protection of the audit log against changes.
- Strengthened auditing of changes to sign-in tokens and API keys.
- Strengthened protection of record data in ruleset reports.
- Web app: Replaced the ruleset editor with a simpler one, where rules are edited in place as a table of conditions and results, with tests and versions, and each new ruleset chooses what kind of result it produces.
- Web app: Added a required Reason to the Run dialog when running chosen blocks or a past window, shown on the run's page.
- Web app: Fixed steps a backfill run leaves out showing as failed on the run canvas and Timeline; they now show as left out, with the reason.
- Web app: Added a US counties map to dashboards, so a state map can drill through to its counties.
- Web app: Fixed map tooltips and click targets sitting away from the drawn regions in some browsers.
- Web app: Changed the dashboard chart editor to a large dialog with tabbed settings, previewing the chart at its size on the dashboard.
- Web app: Removed the separate Analytics page; dashboards that still show its charts keep them until they move to built-in dashboards.

## 2026-11-19
- Improved the data catalog so tables list their columns, types and units with platform descriptions, and limited a tenant's own edits to table and column names and descriptions.
- Strengthened auditing of sign-ins with Google and Microsoft accounts.

## 2026-11-18
- Added checks of the values and references given to each workflow step; a missing required input, a value of the wrong type or an option the step does not offer now prevents publishing.
- Fixed workflow runs that resumed after a pause sometimes finishing without running their remaining steps, and several smaller issues with how steps read their inputs.
- Added a credential check for every supported connection sign-in method, run when credentials are saved or tested.
- Added more HubSpot options to workflow blocks: edited contacts, calls, emails, meetings, deals, notes and tasks, a contact filter and lifecycle tracking, all off unless chosen.
- Added a team filter to the QA and signals workflow blocks.
- Added an option to leave chosen phone lines out of RingCentral recording sync.
- Added rulesets to the copilot: it can read, check and try rulesets, and prepare changes to them, which are made only after you confirm them.
- Added editing of workflows built from activities to the copilot, with changes made only after you confirm them.
- Improved the Claude connector with built-in guidance and ready-made prompts for reviewing a QA form, auditing signals, building a dashboard for a question and exploring your data.
- Fixed the copilot cutting off replies that took more than a few seconds to start.
- Fixed copilot links to workflows not opening the right part of the workflow page.
- Improved dashboard loading speed.
- Strengthened workflow webhook security: webhook keys are now generated by the platform, stored securely and shown only once.
- Strengthened protection of stored integration credentials.
- Strengthened auditing of switches between tenants.
- Web app: Added Workflow Studio, one page with Properties, Blocks, Activities, Code, Runs and Versions tabs to build, check and run a workflow, with a searchable step catalogue grouped by integration and help on every step setting.
- Web app: Added lists to choose from for step settings that refer to data sources, AI models, reference datasets, QA forms, connections, agents, customers, HubSpot, CallRail and Microsoft 365 items, searched on the server when a list is long.
- Web app: Changed the workflow Code tab to check a definition against the platform's own definition rules.
- Web app: Added starting a new workflow from a template; it is always created as a draft to review and publish.
- Web app: Added the triggers that start a workflow to its page, where schedules and webhooks can be added, edited, switched off and removed, and moved the Triggers page under Workflows. ([details](details/2026-11-18-workflow-webhooks.md))
- Web app: Added Last run, Starts on, authoring, integrations, 7-day run and failure counts and step count columns to the workflows list, and a Health card on a workflow's Properties tab.
- Web app: Renamed decision policies to Rulesets, and grouped Definitions, Triggers, Rulesets and Run History under one Workflows menu.
- Web app: Added a ruleset editor with Facts, Rules, Results, Versions and Code tabs, where rules and conditions are edited as a form and every issue is shown where it is.
- Web app: Added fact lists per tenant for rulesets, shown by your tenant's names for them, with an explanation when a ruleset reads a list your tenant does not have.
- Web app: Added a summary of what a ruleset or workflow change would do to the copilot's confirmation card, with any problems listed first.
- Web app: Fixed copilot links dropping parts of their address, such as opening a ruleset's default version instead of the one linked.
- Web app: Added provider availability to the integrations catalog, with Enable and Disable for tenant administrators and Contact Sales for providers available on request.
- Web app: Improved connection forms to keep their fields in the intended order.
- Web app: Added a Map chart type to dashboards that shades US states or supported county maps by a query's values, and can draw your own regions as a region map or as outlines.
- Web app: Changed clickable dashboard values to look like plain text until you point at them, and one-row cards to show their description as a tooltip.
- Web app: Fixed dashboard cards where an expanded description squeezed the chart, an X-axis title overlapped the legend, or a one-row text card cut off its second line.
- Web app: Fixed dialogs showing about twice as wide as intended.
- Web app: Fixed manual evaluation forms with an Observational question that has no options, which could not be submitted, and Observational answers not being saved.
- Web app: Strengthened protection of the requests the web app sends on your behalf.

## 2026-11-14
- Completed the removal of the Halt workflow step: a workflow that still contains one can no longer be started, and past runs that ended at a Halt keep their status.

## 2026-11-13
- Added transcript search to the copilot: it can find conversations by what was said over a date range, count matches by day, agent, queue and more, read whole calls, and link to the moment something was said.
- Improved the copilot's handling of failed actions, so it learns why an action failed and can correct its next attempt.
- Fixed the copilot sometimes saying it could not start workflow runs.
- Changed workflow publishing to refuse workflows that contain a Halt step; use the run summary instead. Workflows already published with a Halt step keep running.
- Fixed filters on transcript, quality and insights data that are meant to ignore letter case matching only the exact case.
- Web app: Added chart variants and editor controls to dashboards, including a second value axis, line styles and markers, stack groups, horizontal bars, goal lines and shaded bands, donut, half and two-level pies, scatter trend lines and grouped treemaps.
- Web app: Added expandable card descriptions on dashboards, and an option to show a card's description as a tooltip.
- Web app: Added links that open a call's transcript at a specific moment, which the copilot uses in its transcript search results.
- Web app: Added a notice in copilot replies when an action fails for a reason it cannot fix itself, with a reference to give support.
- Web app: Fixed dashboard chart options that had no effect: legend position, series breakout, distinct colours beyond the fifth series, and PNG download.
- Web app: Fixed sankey charts not labelling their nodes and rendering blank when a value appeared on both sides.
- Web app: Fixed the dashboard Edit card dialog's controls sliding off-screen for cards with a long description or a wide table.

## 2026-11-12
- Added workflow help to the copilot: it can look up workflows and runs and prepare changes to them, which are made only after you confirm them.
- Changed copilot conversations so that only the user who had them and administrators can read them.
- Added backfills of a past date range to workflows built from blocks, optionally for only some of their blocks; a running backfill no longer causes the scheduled run to be skipped.
- Added a run summary to workflows, recorded when a run reaches its end.
- Added an option to keep HubSpot contacts up to date when they are edited after they were created.
- Improved workflow validation so problems with a stored decision policy are shown on the step and field they belong to.
- Improved workflow validation speed for very large workflow definitions.
- Strengthened auditing of account changes made through API clients.
- Web app: Added a Decision policies section for creating, versioning and activating stored decision policies, and the option to use a stored policy in a workflow step.
- Web app: Added a Blocks view for workflows built from blocks, where they can be viewed and edited block by block.
- Web app: Added a run view grouped by block, and options in the Run dialog to run only some blocks or backfill a past date range.
- Web app: Added a confirmation card for workflow changes the copilot prepares, and the copilot can now point to steps on workflow and run diagrams.
- Web app: Added a Finish step to the workflow designer for editing a workflow's run summary; the Halt step is no longer offered.
- Web app: Added searchable pickers in the workflow designer for inputs that refer to forms, signals, connections or other workflows.
- Web app: Added an editor for signal path maps in the workflow designer.
- Web app: Added the Completed with failures run status and skipped steps to workflow run views.
- Web app: Improved the workflow designer to hide inputs that are filled in automatically unless a step sets them.
- Web app: Fixed the cursor being lost when a workflow designer field switched editors while typing.
- Web app: Strengthened protection of web app pages.

## 2026-11-10
- Fixed customer lifecycle tracking keeping entries for contacts that had since been excluded, which could inflate funnel counts.
- Strengthened auditing of changes to user roles, permissions and account membership.
- Strengthened protection of platform credentials.

## 2026-11-07
- Maintenance and reliability improvements.

## 2026-11-06
- Fixed very large numeric identifiers losing precision when passed between workflow steps.
- Strengthened data isolation between accounts in workflow runs.

## 2026-11-05
- Fixed calls whose recording or transcript arrived after the call itself not showing that transcript or audio.
- Fixed HubSpot calls sometimes reaching transcripts, signals and reports a day late.
- Improved nightly data processing so it fully catches up in one run after a delayed or missed night.
- Fixed dashboard queries that cannot run showing a generic error; they now explain why the query was refused.
- Fixed some automated quality evaluations failing to complete.
- Improved workflow run reports so steps that had nothing new to process are no longer flagged as warnings.
- Strengthened auditing of changes to workflows, including who made each change.
- Strengthened access controls for workflows.

## 2026-11-04
- Maintenance and reliability improvements.

## 2026-10-31
- Fixed workflow runs failing when an interrupted step could not be restarted straight away; the step is now retried with its remaining attempts first.

## 2026-10-30
- Strengthened auditing of account sign-in and sign-out.
- Strengthened protection of customer data processed by AI services.
- Web app: Added Open and Preview actions to the dashboard views list, so draft and disabled views can be checked before they go live.
- Web app: Fixed options in dashboard filter drop-downs being cut off so that similar names could not be told apart.
- Web app: Fixed tables picked from the data catalog in the SQL query editor being rejected on save.
- Web app: Improved admin screens to hide options that account admins cannot use, instead of showing an error when they are opened.
- Web app: Fixed copilot tour steps closing on their own before Done or Next could be pressed.
- Web app: Strengthened browser security protections.

## 2026-10-25
- Maintenance and reliability improvements.

## 2026-10-24
- Maintenance and reliability improvements.

## 2026-10-23
- Fixed requests sometimes being refused as too frequent when several users signed in from the same network.
- Strengthened security of platform services.

## 2026-10-20
- Fixed completed contacts from the NICE CXone integration not being processed.
- Strengthened security of account sign-in and platform services.

## 2026-10-19
- Added Workflows: build automation workflows in a visual designer, save drafts, check and publish versions, revert to earlier versions, and start runs with their own inputs.
- Added a run viewer for workflows, with each run's step-by-step history and progress for repeating steps.
- Improved workflow run reliability: interrupted or waiting steps now resume correctly, and runs no longer report success before every step has finished.
- Added tools to the Spearfish connector for AI assistants for managing account users and roles and creating dashboard workspaces, and gave the connector a clearer display name.
- Added a filter for interactions with or without a transcript.
- Added support for importing interactions from bulk text-file exports made by other systems.
- Added a QA option to score every leg of a multi-leg call, such as a virtual agent handing over to a person, as one conversation.
- Fixed manual QA evaluations hiding the AI evaluation of the same call, and evaluation details showing only one question for some forms.
- Fixed QA evaluations that rely on signals sometimes being scored before those signals were available.
- Added date ranges and per-signal totals to signal metrics.
- Fixed new signals being shown as overrides of a global signal, signal versions always showing 1, and changes to global signals being slow to reach every account.
- Improved signal extraction speed on large batches and fixed interactions occasionally being missed under load.
- Fixed sign-out failing for some applications.
- Fixed some connected applications getting stuck on the consent screen during sign-in.
- Strengthened protection of account sign-in, sessions and access permissions.
- Web app: Fixed users with workflow trigger or webhook permissions being unable to open the Triggers and Webhooks screens.
- Web app: Added Capture evidence and Capture reasoning options to the signal editor.
- Web app: Fixed columns on the Signals list appearing empty because they sat off-screen.
- Web app: Improved Transcripts to open on the newest interactions, with the "Has transcript" filter on by default.
- Web app: Improved Evaluations to open on the newest evaluations.
- Web app: Improved evaluation evidence so quotes link to the right point in the conversation, showing "No start time" when none is known.
- Web app: Fixed switching between accounts sometimes returning you to the account you started on.
- Web app: Fixed account management actions being shown to users who are not permitted to use them.
- Web app: Improved the data deletion audit log, which is now downloaded as a file.
- Web app: Fixed transcript details showing a quality assessment loading error; scores remain in the Evaluations section.
- Web app: Fixed archived dashboard views appearing clickable in the views list.

## 2026-09-17
- Maintenance and reliability improvements.

## 2026-09-16
- Strengthened access controls for user role management.

## 2026-09-15
- Web app: Added drill-through and clickable links to dashboard tables, KPI tiles and gauges.
- Web app: Added dashboard table column settings (labels, hidden columns, number formats and column order) and suffixes such as % for KPIs and gauges.
- Web app: Fixed gauges with wide colour bands, and gauges on short cards, displaying incorrectly.
- Web app: Fixed drill-through banners so they say accurately whether the destination page applied the filter.

## 2026-09-12
- Fixed signal values from reference lists showing as "(unmapped)" in reports instead of their labels.

## 2026-09-11
- Fixed evidence quotes in QA evaluations so they point to the right moment in the call transcript.
- Web app: Added an audit log of completed data purges and deletions to the Data Retention & Deletion section.

## 2026-09-07
- Fixed an issue where some CallRail call and text records could be missing after data was refreshed.

## 2026-09-06
- Fixed an issue where some dashboards with filters could fail to load.
- Fixed an issue where creating or archiving a signal definition could fail.
- Web app: Added multi-select filters to dashboard views that match any of the selected values.
- Web app: Added per-card filter connections, so the same query can be filtered differently on different dashboards.
- Web app: Added a warning that lists every other dashboard view affected before you remove a shared filter connection.
- Web app: Added restoring archived dashboard views, and duplicated views now always get a unique name.
- Web app: Added support for exact card positions on dashboard pages, including layouts with gaps.
- Web app: Fixed saving a dashboard undoing changes made elsewhere, such as a rename in another tab, and editing a query removing its filter connections.
- Web app: Improved dashboard loading so filtered cards no longer briefly show unfiltered data.
- Web app: Improved the dashboard editor so the selected card stays selected when cards are reordered, removed or duplicated.
- Web app: Improved the Edit query dialog to use more of the screen.
- Web app: Added a Data Retention & Deletion section to account details, where admins can set how long data is kept and request full deletion of the account's data.
- Web app: Improved the Inbox label for stage review items, which now read "Outcome review".

## 2026-09-04
- Added a warning when editing a query that other dashboards also use.
- Fixed date filters and some dashboard actions failing on certain dashboards.
- Fixed single sign-on into Metabase failing when started from the Metabase login page.
- Improved QA evaluations so questions about timing, such as greeting speed and long silences, can now be answered.

## 2026-08-31
- Fixed QA evaluations sometimes leaving most questions in a form section unanswered.
- Fixed QA evaluations sometimes being scored against an unpublished draft of a form instead of the published version.
- Improved reliability of recording imports from NICE CXone.
- Web app: Fixed "not found" pages taking around 30 seconds to appear.
- Web app: Fixed copied links to Inbox items not opening the item.
- Web app: Fixed the Inbox failing to load when it contained item types it did not recognise.
- Web app: Added stage review items to the Inbox, with their own filter.

## 2026-08-29
- Improved identification of which speaker is the agent and which is the customer in call transcripts, so QA questions that depend on who spoke can now be scored.

## 2026-08-28
- Fixed HubSpot form submissions not being linked to the matching customer.

## 2026-08-27
- Improved matching of the same customer across connected sources that share a phone number or email, and used that unified identity in customer lifecycle tracking.
- Web app: Improved the Signals authoring form: related settings are grouped together, the question to ask is kept separate from the description, and long descriptions no longer block editing.

## 2026-08-26
- Improved signal definitions with a separate AI instruction field, so editing a signal's description no longer changes how the signal is evaluated.

## 2026-08-25
- Fixed CallRail call and SMS times being off by several hours.
- Strengthened access controls and error handling across the platform.
- Web app: Improved the look and feel of the web app with a refreshed visual design, new typography, polished dialogs and tables, and a reorganised sidebar.
- Web app: Improved accessibility by adding labels to icon-only buttons.
- Web app: Improved Integrations navigation so Connections, Workflow Actions, Triggers and Webhooks appear as sub-items in the sidebar.
- Web app: Improved Signals authoring with a simpler editor, a choice between AI-answered and query-based signals, and version history with revision comparison.
- Web app: Fixed saving changes to existing signal definitions, and removed an unnecessary error message on the Signals page.
- Web app: Added Signal Config administration for managing tiers, vocabularies, subjects and personas.
- Web app: Added a detail view to the Feedback list, where reviewers can open an item, act on it, jump to the record it is about and filter by status.
- Web app: Improved QA feedback submission to record the kind of feedback and any structured corrections.
- Web app: Improved the transcript timeline so sentiment, topic, intent and entity annotations appear as tags on the conversation turn they belong to.
- Web app: Fixed misleading "not found" messages when a page failed to load for another reason.
- Web app: Fixed the app not following a light/dark mode change in your operating system until the page was reloaded.
- Web app: Fixed the sidebar sometimes highlighting the wrong item after using browser back/forward.
- Web app: Strengthened protection of sign-in credentials and account sessions.

## 2026-08-20
- Fixed HubSpot calls showing blank agent and customer names.

## 2026-08-19
- Fixed the inbox showing only one finding when a single call had several.
- Fixed QA questions returning "insufficient evidence" when the form did not allow that answer.

## 2026-08-18
- Added a Claude Code plugin that sets up the Spearfish connector and its guides in a few commands.
- Fixed sign-in for the Spearfish connector in AI assistants such as Claude, so the login and consent steps now complete.
- Fixed HubSpot call recordings not downloading.
- Improved HubSpot imports so calls and activities fall in the right date range, link to the right contacts, and show agent names.
- Improved the reliability of NICE CXone data imports when NICE responds slowly.
- Added sorting by name and created date to the Connections list.
- Fixed filtering connections by status returning incomplete pages and wrong totals.
- Fixed updating a dashboard workspace clearing its description or theme when those fields were left out.
- Improved error handling and validation for dashboard date filters, saved queries and workspace imports.
- Web app: Added a Form History tab to QA forms that compares any two versions of a form and charts each question's score over time.
- Web app: Improved Inbox alert details to show a plain-language description of the alert condition.
- Web app: Improved the Inbox header so its backlog count is clearly labelled as open plus in progress.
- Web app: Fixed column sorting on the Integrations Connections list.
- Web app: Fixed users being signed out of the whole app when a single page failed to authorize.
- Web app: Improved error messages so unexpected server errors show a clear, generic message, including during password reset.
- Web app: Added a Retry button when Analytics fails to load.
- Web app: Fixed the Jobs and Batches links in Settings, which led to a missing page.
- Web app: Fixed Dashboards breadcrumbs showing an internal key instead of the view's name.
- Web app: Fixed an unnecessary error message on some connection detail pages.
- Web app: Fixed the Flows picker in workflow actions showing a blank tab instead of a "No flows available" message.

## 2026-08-11
- Maintenance and reliability improvements.

## 2026-08-10
- Fixed removing a default dashboard assignment in dashboard workspace settings.
- Improved the reliability of call transcription when processing large volumes of recordings.

## 2026-08-09
- Maintenance and reliability improvements.

## 2026-08-07
- Added importing and transcription of HubSpot call recordings.
- Improved the speed and reliability of importing call recordings from NICE CXone.
- Fixed QA form versions always showing an evaluation count of zero.

## 2026-08-06
- Maintenance and reliability improvements.

## 2026-08-05
- Improved the Inbox with Open, Working and Closed sections, each with its own pages, and filters that accept several values at once.
- Fixed dashboard filters that depend on another filter so their options narrow correctly when the two filters are on different charts.
- Added an option for signals to include a short plain-language explanation, shown on interaction alerts.
- Improved the speed and reliability of call recording imports from NICE CXone.
- Fixed delays in processing newly imported interaction data.

## 2026-08-04
- Web app: Fixed the Channel badge on transcripts so each channel (voice, chat, email, SMS and so on) shows its own icon.

## 2026-08-03
- Changed the agents list to show only active agents by default, with an option to include inactive agents.

## 2026-08-02
- Maintenance and reliability improvements.

## 2026-07-30
- Strengthened API key security: new API keys now expire after at most one year.
- Added optional supporting transcript quotes to interaction alerts, along with clearer alert titles and descriptions.
- Fixed importing of completed contacts from NICE CXone so new contacts are picked up reliably.

## v4.35.2 — 2026-07-28
- Fixed a reliability issue in NICE CXone interaction ingestion where recently completed
  interactions could be silently skipped; ingestion now tolerates delayed update timestamps.

## v4.34.3 — 2026-07-27
- QA evaluation workflows can now fan out across all production QA forms.

## v4.33.6 — 2026-07-27
- Process-management and CRM integrations generalized into a source-neutral model,
  enabling additional CRM/case-management providers.

## v4.32.1 — 2026-07-24
- NICE CXone ingestion supports allow/deny filtering by skill.

## v4.31.1 — 2026-07-24
- Fixed mapping of individual NICE CXone contact lookups into the interaction store.

## v4.30.10 — 2026-07-24
- Faster transcript interaction search (query consolidation).

## v4.29.4 — 2026-07-23
- Faster QA evaluation list loading.
- Bulk ingestion pipeline for Connect rubric signals.
- Transcript support for asynchronous conversation channels (accreting transcripts).

## v4.28.1 — 2026-07-23
- Fixed case lookups in Connect enrichment to key on the source interaction.

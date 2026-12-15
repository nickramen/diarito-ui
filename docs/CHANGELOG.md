# 2.21.0 — The Digital Notebook

- Mi Diarito is the default app destination for onboarded accounts, including after saving a diary.
- Adds a responsive notebook with two adjacent pages on desktop, one page on smaller screens, today page, real month bookmarks, previous/next navigation and a compact table view.
- Keeps original text, optional photos, privacy, existing review status and existing actions. No storage migration, new correction marks or public-site redesign.
- Table preference is browser-local per account; the existing feed remains accessible.

# 2.20.0 — MVP V1 browser-local demo

- Enables registration, login/logout, unique local accounts and resumable ES/KO onboarding with optional photo.
- Adds daily-question challenge, diary CRUD with three privacy modes and a chronological 26-post Community feed.
- Implements grouped human fragment corrections, selective acceptance, preserved originals, clean versions and OIO rewrites.
- Provides an explicitly labeled rule-based AI demonstration, with truthful unmatched-text behavior.
- Adds profiles, connection requests, basic word collections, activity leaderboard, notifications and local moderation.
- Adds compact shared inputs, reply timestamps and dashed correction containers.
- Preserves the public website and UI Library; adds public guidelines and leaderboard.
- Adds portable data export/import and meaningful storage/controller tests. Full walkthrough and production gaps: MVP-V1-DEMO.md.

# Changelog

## 2.19.0 - Phone correction walkthrough + cycle background

- Replaced all four learning-step illustrations with image placeholders.
- Moved the faded grid to the full sticky learning-section background.
- Rebuilt human feedback as a vertical Diarito feed demo inside a phone.
- Added animated text selection, Flaticon cursor movement, Corregir action, button bounce, screen blur, human-correction sheet, typed suggestion/explanation, submit interaction and published correction state.
- Added equivalent Spanish and Korean correction examples.
- Reused canonical Diarito form/feed/button patterns.
- Added visibility-aware looping, language-change restart and reduced-motion final state.
- Bumped cache/version references to 2.19.0.


## 2.18.4 - Photo placeholder + interactive feedback demo

- Replaced the Write illustration with a simple localized photo placeholder.
- Added a radial center-to-edge fade over the grid background.
- Forced the feedback title into two lines.
- Rebuilt the feedback card into a three-state animated product demo.
- Added automatic cycling, manual state selection and reduced-motion handling.
- Added ES/KR strings for the new UI.
- Kept the announcement compact on mobile.
- Bumped cache/version references to 2.18.4.


## 2.18.3 - Compact banner + learning step

- Reduced announcement banner height, type and close control.
- Compacted sticky learning number, title, illustration and spacing.
- Reduced illustration footprint so description remains visible within the viewport.
- Added matching tablet/mobile compaction.
- Kept sticky scroll state transitions unchanged.
- Bumped cache/version references to 2.18.3.


## 2.18.2 - Step visuals + language cleanup

- Added four step-specific responsive SVG illustrations to the sticky learning section.
- Visuals now change together with the active scroll step.
- Removed remaining English-facing copy from the Korean landing, including `target language` and English learning labels.
- Localized the announcement eyebrow, beta/footer/interface labels and Korean theme labels.
- Kept all illustrations monochrome and token-driven.
- Bumped cache/version references to 2.18.2.


## 2.18.1 - Centered sticky learning focus

- Removed the learning-cycle left column and its global heading/description.
- Removed the progress bar and step rail.
- Centered the active learning step.
- Replaced the step icon with its 01–04 number.
- Removed the duplicated small number.
- Preserved the scroll-driven step changes and mobile sticky behavior.
- Bumped cache/version references to 2.18.1.


## 2.18.0 - Sticky learning narrative + UI system alignment

- Replaced the circular learning diagram with a sticky scroll-driven four-step experience.
- Added scroll-controlled focused steps and progress.
- Added clickable step navigation and dedicated mobile behavior.
- Loaded the canonical Diarito UI system on the landing.
- Adopted canonical section, container, button and progress components.
- Mapped landing semantic roles to shared Diarito tokens.
- Preserved the existing ES/KR copy.
- Bumped cache/version references to 2.18.0.


## 2.17.0 - Circular learning loop

- Removed any possible top separator between the announcement and sticky header.
- Kept only the header bottom border.
- Replaced the four learning cards with a two-column layout and circular SVG loop.
- Added four interactive SVG arc segments with arrowheads.
- Connected hover/focus states between learning nodes and SVG segments.
- Added SVG draw-in animation on reveal.
- Added mobile vertical connected fallback.
- Kept all learning-loop copy unchanged in ES/KR.
- Bumped public cache/version references to 2.17.0.


## 2.16.0 - Conceptual mission + social footer

- Restored header bottom border; removed header top border.
- Removed `.landing-kicker::before` across the landing.
- Widened the hero media surface without reducing its height.
- Reworked the mission principles into conceptual visual cards.
- Added three-layer footer navigation, social links and legal/development row.
- Added ES/KR footer translations.
- Kept public sections divider-free outside the hero/footer structures.
- Bumped public cache/version references to 2.16.0.


## 2.15.0 - Interactive landing depth

- Separated the hero floating cards and added visual connectors.
- Added Flaticon icons to hero context cards and the image placeholder.
- Replaced directional UI arrows with `fi fi-rr-angle-double-right`.
- Added richer hover/active behavior to the learning principles.
- Reworked the learning loop into interactive cards with icon-led stages.
- Added interaction cues to the human-feedback example.
- Reworked the trust area into interactive cards.
- Kept the landing monochrome and shadow-free.
- Bumped public cache/version references to 2.15.0.


## 2.14.1 - Landing proportion + section cleanup

- Widened the hero text column to keep the H1 within two desktop lines.
- Removed alternate section backgrounds.
- Removed section divider borders except for the hero bottom border.
- Changed the sticky header separator to a top border.
- Widened title columns in two-column editorial layouts.
- Bottom-aligned mission, feedback and trust columns.
- Removed CTA/footer divider lines.
- Updated public cache/version references to 2.14.1.


## 2.14.0 - Landing hero + bilingual/theme interactions

- Rebuilt the public hero with a two-column marketing layout.
- Added an informational black announcement banner.
- Added Login, ES/KR language switch and Light/Dark theme controls.
- Added hero image placeholder and floating micro-metric cards.
- Restored the Diarito grid matrix background treatment in the hero.
- Added full Spanish/Korean public landing translations.
- Added section/container spacing conventions with minimum 2rem mobile side padding.
- Added subtle reveal, hover, float, language-fade and hero parallax microinteractions.
- Added reduced-motion support.
- Added `assets/js/landing.js`.
- Bumped public cache/version references to 2.14.0.


## 2.13.1 - Spanish public landing page

- Translated all visible public landing-page copy to Spanish.
- Updated `lang`, page title, metadata, navigation, learning-loop copy, feedback example, trust content and CTA/footer text.
- Kept `ui-components.html` as the English component-library documentation.
- Updated public asset/version references to 2.13.1.


## 2.13.0 - Public landing page + component library split

- Moved the existing component-library index to `ui-components.html`.
- Added a new public-facing Diarito landing page at `index.html`.
- Added monochrome landing-page styles with no shadows or gradients.
- Grounded landing copy in the Diarito mission, three learning factors and Write → Exchange → Understand → Make it your own loop.
- Added a Website link from the UI library back to the landing page.
- Bumped public asset cache versions to 2.13.0.


## 2.12.0 - Overlays + advanced social/gamification

- Compacted Modal header/body/footer to the same density as canonical cards.
- Restyled Drawer / offcanvas as a floating rounded Diarito panel.
- Restyled Mobile bottom sheet with Diarito action rows and improved responsive behavior.
- Added a visible Product utilities index with direct links to the 2.11 utilities.
- Added Reaction picker.
- Added Reputation card.
- Added Leaderboard.
- Added Correction voting.
- Added Chat / direct messages.
- Added Audio player / recorder with MediaRecorder support.
- Added Achievements.
- Added XP / level progression.
- Added Quests / challenges.
- Added Marketplace browse/listing and detail patterns.
- Added reusable native-JS behavior for reactions, correction voting, chat and audio recording/playback.


## 2.11.0 - Reusable product utilities

- Added Inline text selection toolbar.
- Added Correction anchor / highlighted text.
- Added Media viewer / lightbox.
- Added Media upload queue / reorder.
- Added Report / moderation form.
- Added User safety actions.
- Added Onboarding / multi-step progress.
- Added Language selector / language pair.
- Added Avatar / photo uploader.
- Added Date navigator / diary calendar header.
- Added Grouped search results.
- Added Notification center composition.
- Added Context banner / inline system notice.
- Added Mobile bottom sheet.
- Added reusable native-JS behavior for the interactive product utilities.


## 2.10.0 - Compact density pass

- Reduced shared card header/body/footer padding.
- Reduced documentation showcase padding and internal spacing.
- Compacted feed composer/feed items, notifications and inline replies.
- Compacted quoted/reposted entries, link previews, attachment rows, media placeholders and collection rows.
- Lowered attachment-style title size/weight and supporting-copy emphasis.
- Compacted draft rows, correction panels, OIO steps and publication warnings where the same density pattern applies.


## 2.9.1 - Diary surface cleanup

- Removed horizontal rules from Diary entry cards.
- Removed the Unified feed experiment / Daily Question comparison.
- Removed focus-ring/accent-border emphasis from entry, feed, reply and generic textarea writing surfaces.
- Kept normal focus treatment for inputs and selects.


## 2.9.0 - Unified Diary entry family

- Merged the ruled Note card writing treatment into the canonical Diary entry body.
- Simplified Diary entry actions to icon + count and added correction counts before saves.
- Removed Community visibility metadata from published-entry footers.
- Added an optional lock treatment for private entries in owner-profile contexts.
- Added text-only, single-image and multi-image Diary entry examples.
- Added a responsive photo gallery with +N overflow overlay.
- Kept tags on Diary entries and moved media to the end of the body.
- Converted Daily Question responses to the same Diary entry component.
- Removed Note cards as a standalone documentation showcase and reframed Note previews as Entry previews.


## 2.8.0 - Visual refinement and mixed feed experiment

- Reworked OIO to match the shared card/progress language.
- Reused the Quoted / reposted entry pattern for correction selections.
- Added two side-by-side Diary entry examples with independent heights.
- Added an entry-media example and local demo image asset.
- Unified Diary entry and Note card title typography.
- Added an experimental mixed feed alongside the existing canonical feed.
- Added a Daily Question response card that borrows Note card styling while preserving author, metadata and social actions.


## 2.7.0 - OIO flow, avatar system and card alignment

- Split Diary entry / post card footer into left-side interactions and right-side entry metadata.
- Changed light-mode semantic text colors from Tailwind 700 shades to their Tailwind 500 state colors.
- Kept semantic labels at font weight 500.
- Expanded avatars to xs, sm, default, lg, xl and profile sizes.
- Added photo-aware avatars with automatic initial fallback.
- Increased the Profile / author header avatar to the profile size.
- Added OIO learning progress.
- Added Human correction composer.
- Added Try Again / rewrite.
- Added Community publication warning.


## 2.6.0 - Diary interaction completion

- Matched Button Group sizing more closely to the Tabs visual rhythm while preserving independent pressed states.
- Kept Dropzone on the canonical surface color during hover and drag-over.
- Added Inline reply composer.
- Added Long entry / Read more.
- Added Profile / author header.
- Added Mention token with reusable remove behavior.
- Added Language correction / suggestion.
- Added generic expandable-entry behavior.
- Added demo reply publishing and correction acceptance.
- Extended Diarito product-pattern governance for replies, long posts, profiles, mentions and corrections.

## 2.5.0 - Consolidation and missing product patterns

- Reworked Button Group to use a quiet selected surface while preserving independent pressed states.
- Moved Input Group and Combobox / autocomplete demos into the Forms showcase.
- Added a real @mention combobox example.
- Changed Dropzone to the standard white surface.
- Made Confirmation Dialog reuse the exact canonical Modal anatomy.
- Changed inline autosave state colors to semantic Tailwind 500 bases.
- Added functional portaled dropdown actions to both Note Cards.
- Added generic copy-to-clipboard behavior for Input Group actions.
- Added Link preview / embed.
- Added Quoted / reposted entry.
- Added Share & access panel.
- Added Draft entry row.
- Expanded governance rules to clarify Button Group vs Tabs, form composition, modal confirmation, autosave color and product-pattern reuse.

## 2.4.0 - Diarito product-language layer

- Added Entry / post composer.
- Added Diary entry / post card.
- Added shared post action bar.
- Added Comment + reply thread.
- Added Visibility selector.
- Added Mood / check-in selector.
- Added Attachment preview / media group.
- Added Entry metadata row.
- Added Day / date divider.
- Added Daily writing prompt card.
- Added Draft / autosave indicator.
- Added Notification item.
- Added Member mini profile.
- Added Language practice block.
- Added Writing streak / calendar heatmap.
- Unified entry-action styling with the existing feed-action contract.
- Added generic pressed/toggle behavior for reusable product actions.
- Extended governance rules for Diarito-specific product composition.

## 2.3.0 - Application-ready component layer

- Added toast/snackbar notifications.
- Added skeleton loaders and spinner.
- Added progress bars.
- Added breadcrumbs.
- Added standalone pagination.
- Added button groups.
- Added input groups.
- Added combobox/autocomplete.
- Added file upload/dropzone.
- Added drawer/offcanvas.
- Added popover.
- Added confirmation dialog.
- Added segmented control.
- Added activity/timeline pattern.
- Added advanced table states and bulk row selection.
- Added reusable native-JavaScript behavior for the interactive components above.
- Extended governance rules for navigation, forms, overlays, feedback and data-table states.

## 2.2.5 - Page shell, row actions and ruled-note refinement

- Removed double horizontal padding from the Page shell demo.
- Prevented a notebook rule from appearing above the first line of ruled-note text.
- Added working dropdown menus to all data-table row ellipsis actions.
- Added reusable portaled dropdown positioning for menus inside overflow containers.
- Renamed the table CTA from Add member to Add.
- Added a top border to the sticky navstrip.
- Increased the hero grid to 20px x 20px.

## 2.2.4 - Responsive containers, hero grid and table refinement

- Added a 10px x 10px neutral grid background to the hero only.
- Reworked the shared container contract to use horizontal padding and a larger responsive gutter.
- Unified documentation topbar, hero, nav, sections and footer bands on the shared container contract.
- Added compact theme-aware page scrollbars.
- Removed internal vertical scrolling from the data table and kept horizontal overflow only.
- Expanded the data-table demo to 10 records.
- Compacted the Filter count tag.
- Switched pagination arrows to double-angle icons.
- Fixed the oversized mobile toolbar gap.

## 2.2.3 - Header, table filters and ruled-note refinement

- Restored the bottom border on the sticky top header.
- Replaced inline data-table filters with a Filter modal.
- Added status, role, native-language and learning-language filter controls.
- Added active-filter count feedback to the table toolbar.
- Decoupled note-card heights so each card sizes independently.
- Removed the forced note-body minimum height.
- Fixed ruled-note selector specificity so horizontal lines render inside the body only.

## 2.2.2 - Note cards and advanced data table

- Reworked note cards into a shared card header/body/footer structure.
- Displayed both note variants in one desktop row with responsive single-column fallback.
- Limited notebook ruling to the ruled note body and synchronized rule spacing with line-height.
- Added a reusable scrollable data table with toolbar, search, filters, sticky headers and pagination.
- Added lightweight interactive filtering to the table demo.

## 2.2.1 - Visual QA refinement

- Removed the sticky topbar compositing seam by using a solid page-background surface.
- Unified the radius demos so 16px and 12px samples share the same visual treatment.
- Normalized form label/control spacing.
- Made all alert examples dismissible with neutral hover behavior.
- Moved Actions to the end of the overlay demo.
- Made the activity chart fill its chart card.
- Changed mock-window body padding to `0 var(--diarito-space-5)`.
- Added standard and ruled long-form note card patterns.
- Removed Quick actions from the canonical component library.

## 2.2.0 - Interaction, feed and governance refinement

- Removed sticky navigation artifacts and hid tab/nav scrollbars without removing scroll behavior.
- Simplified icon boxes to one canonical style plus a large variant.
- Extended semantic alert text coloring.
- Split tabs and accordion demos and added smooth accessible accordion behavior.
- Fixed dropdown/tooltip overlay clipping and added a shared z-index scale.
- Matched pricing elevation to the feed mock-window elevation and tightened shadow tokens.
- Rebuilt the feed as a scrollable interactive demo with more realistic content.
- Added dark, gray and semantic tag variants.
- Improved quick-action hierarchy and hover behavior.
- Restored and modernized the original Diarito governance rules.
- Rebuilt the footer into three full-width bordered bands.

## 2.1.0 - Light/dark themes, sharper shape and small default buttons

- Added semantic light and dark theme foundations using `data-theme`.
- Kept light as the explicit default with a pure white body canvas.
- Added a small native `DiaritoTheme` API without system-theme auto detection or persistence.
- Kept Tailwind 500 state bases and added Tailwind 700 state text colors in light mode.
- Added contrast-safe lighter state text roles for dark mode.
- Reduced radius tokens across the system.
- Made the small button size the default and added an explicit medium modifier.
- Updated component and documentation surfaces to consume semantic theme roles.

## 2.0.2 - Documentation canvas and footer refinement

- Changed the library page canvas to soft gray with white bordered showcase cards.
- Removed duplicate topbar section navigation and kept the sticky navigation strip as the single section navigator.
- Standardized section spacing and showcase padding.
- Rebuilt the footer with brand/project link groups, social-channel cards, and a compact copyright row.
- Kept footer and documentation chrome neutral with no theme toggle and no decorative brand colors.

## 2.0.1 - Single-column neutral refinement

- Unified topbar, hero, sticky navigation, sections and footer to one shared max-width.
- Changed the component showcase from bento-style columns to one centered scrolling column.
- Kept lime and purple as palette tokens only; removed their use from active library components.
- Switched semantic states to Tailwind 500: red `#EF4444`, yellow `#EAB308`, green `#22C55E`, blue `#3B82F6`.
- Removed borders from buttons, badges, chips, statuses and alerts.
- Removed the alert left-border treatment.
- Kept structural borders on cards, tables, form fields and overlays.


## 2.0.0 - Neutral-first visual reset

- Rebuilt the active UI component library from scratch while keeping the existing Diarito fonts.
- Shifted the interface to white, gray and black as the primary structural UI language.
- Kept Lime `#F1FF9C` as the main brand color and Purple `#CFA8FF` as a controlled accent.
- Added large light-gray feature surfaces with nested white UI to create a cleaner product-showcase rhythm.
- Reauthored buttons, fields, controls, labels, alerts, cards, lists, tabs, accordion, dropdown, tooltip, modal and empty state.
- Reauthored navigation, feed, note, collection, quick-action, stats, table and page-shell patterns.
- Rebuilt the canonical `index.html` component library as a long-form scrolling visual system instead of a sidebar-driven documentation view.
- Retained `diarito-section` / `diarito-container` composition and modular CSS architecture.
- Retained HTML + CSS + native JavaScript only. React remains out of scope.
- No authentication, backend, database, Supabase or ASP.NET Core added.
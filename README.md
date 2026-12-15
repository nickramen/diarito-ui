# Diarito UI Library 2.21.0

Diarito's reusable HTML, CSS and native JavaScript design system.

## 2.21.0 · The Digital Notebook

The private app now opens Mi Diarito after login (after onboarding and the first challenge for a new account). Existing diary records are presented as an open two-page notebook on wide screens and a single page on smaller screens. Today, earlier entries, month bookmarks, privacy filters and a table view all use the same stored records. Writing, editing and reviewing still open the existing working flows. The Community feed remains available as Tu Diarito. No changes to the public homepage, data schema, correction engine or authentication logic beyond the post-login destination.

## MVP V1 demo · 2.20.0

Diarito now includes a browser-local account and diary experience: onboarding, daily question, chronological feed, human corrections by selected fragments, accepted clean versions and rewrites. Public discovery and the component library are preserved.

Start with `login.html` on HTTPS or localhost. Read [the complete demo guide](docs/MVP-V1-DEMO.md) for accounts, a presentation walkthrough, scope decisions and production prerequisites. `python3 scripts/serve-demo.py` serves the downloaded project locally. No package installation is needed to use the demo.

The AI panel is an explicitly labeled, limited local simulation. Browser-local accounts and moderation are demonstration features, not server security or a production-ready public beta. All initial identities and stories are fictional.

Validation: `node scripts/check.mjs`, `node --test tests/*.test.cjs`, `node scripts/build.mjs`.

### Earlier UI Library releases

The historical notes below describe earlier versions and are retained as a changelog. Disabled authentication described in 2.19.0 has been replaced by the local demo in 2.20.0.


Version 2.19.0 presents human feedback in an animated landscape tablet walkthrough and moves the learning grid treatment behind the entire sticky cycle.











## 2.19.0 layout refinements

- Recent diaries is the only public page without a grid; its language tabs retain their alignment and behavior.
- Membership's opening section ends with a thin bottom border.
- Blog uses a continuous grid behind the hero and all three article cards, including the space below the cards. Reading sections retain a clean background.
- Login and signup use the flat card component with a functional heading, no badge or promotional description, and an opaque theme-aware background. Authentication remains a disabled preview.

## 2.19.0 public site polish

- Public diaries start with left-aligned language tabs and posts. The visual title, introduction and count are removed; fictional fixture disclosure is retained discreetly at the closing invitation.
- Removes reply-level filters, labels and left border. Replies show their type through a comment or pencil icon, followed by a heart and count. The conversation toggle and post language filters remain.
- Reuses the membership FAQ on the homepage after pricing and before the closing CTA, with keyboard-accessible native details, smooth height animation and reduced-motion support.
- Public hero areas share the existing grid (the feed tab grid was subsequently removed). The top banner is shortened and linked to membership.
- Removes hover transformations and background changes from the three Why Diarito cards; initial reveal remains unchanged.

## 2.19.0 public pages and unified reply likes

- Four public destinations: Home, Recent diaries, Membership and Blog. Login and signup are separate visual previews, without authentication or collection of credentials.
- Membership details describe the eight planned beta features with examples, the $7 pricing block and unresolved billing interval.
- Blog includes three original bilingual articles with full reading sections.
- Black square brand mark and SVG favicon throughout the public site and component library.
- Simplifies conversation previews and uses the same heart and likes count for comments and corrections; visitor reactions lead to the membership invitation.
- Shared language, theme and navigation across pages.

## 2.19.0 editorial corrections and public feed refinement

- Adds fictional testimonial identities, cropped photographic avatars, country and learning language; retains one concise disclosure in the section kicker.
- Reflows the public diary feed into an avatar/identity header above full-width body and media. Adds illustrative likes, reply and save counts and a concise preview disclosure.
- Replaces the correction accordion with visible inline editorial changes: red strike-through for deletion, green highlight for insertion, both for replacements and reordering.
- Adds at most two example replies per conversation, independent all/comment/correction filters, correction usefulness upvotes and guest membership links.
- Adds the reusable diff/thread pattern and examples to the UI library. Guest votes and other member actions do not create real data.
- Increases the vertical offset of the two confidence cards; stacks without offset on mobile.

## 2.19.0 public discovery and testimonial layout

- Adds four explicitly fictional testimonial examples before membership; replace them with consented, verified user feedback before a real launch. No fabricated star ratings.
- Adds `recent-diaries.html`, a guest-mode discovery feed using the canonical feed-item, avatar, media, tag, attachment and action patterns.
- Fifteen fictional public diary entries (eight Korean, seven Spanish), six existing photographic attachments and two contextual correction examples; no live user data or invented engagement metrics.
- Visitors can filter by diary language; interface language and theme are shared with the homepage. Diary text stays in its original language.
- Guest interaction links lead to the closing membership invitation rather than simulating writes to a nonexistent backend.
- Adds Inicio / Últimos diarios to shared navigation, a discovery link in the community section and a return-to-membership CTA.

## 2.19.0 community and membership landing revision

- Replaces the internal trust/scale messaging with a reciprocal community section and a respectful learning section.
- Adds a single $7 membership offer covering the existing planned diary, exchange, correction, saved-expression, practice, progress and sharing patterns.
- Billing interval, enrollment and checkout are intentionally not assumed; the membership button discloses that registration and payment are not available in this UI prototype.
- Reuses the approved Korean and Latin American community photo collages; existing hero, cat stories, scroll-driven learning cycle and tablet animation remain unchanged.
- Localizes all new copy in Spanish and Korean, updates navigation links, and preserves responsive and dark-mode behavior.

## 2.19.0 tablet correction walkthrough + cycle background

- Keeps the four sticky learning image placeholders and the section-wide fading grid.
- Replaces the portrait phone with a responsive landscape tablet.
- Uses the canonical Diarito feed tabs, composer, avatars, posts and reaction rows; the second diary belongs to @mari.
- Scrolls the feed before selecting a fragment. The cursor follows actual text-range and button geometry, including wrapped lines.
- Keeps a compact correction button visible at the right of the reaction row from the beginning.
- Opens a centred correction modal with side margins and a blurred feed behind it; types the suggestion and explanation.
- Clicks the submit button, closes the modal, bursts confetti from the tablet centre and then publishes Yuna's correction directly below the diary.
- Preserves Spanish/Korean, theme support, reduced-motion final state and visibility-triggered replay.
- Maintains version 2.19.0; the landing CSS and JS cache query has a tablet revision suffix.

## 2.18.4 photo placeholder + interactive feedback demo

- Replaced the Write step illustration with a photo placeholder that only says “Reemplazar esta imagen”.
- Added a center-visible grid that fades outward into the page background behind the photo placeholder.
- Removed drawing/icon/button treatment from the Write photo placeholder.
- Forced the human-feedback heading into two intentional lines without changing its copy.
- Rebuilt the feedback panel as an interactive app demo with Original → Suggestion → Explanation states.
- Added automatic cycling between demo states plus click/focus interaction.
- Added visual state dots, highlighted entry text and active-state movement.
- Added reduced-motion-safe behavior.
- Added full ES/KR strings for the new placeholder and feedback demo labels.
- Kept the announcement compact on mobile as well as desktop.
- Updated cache/version references to 2.18.4.

## 2.18.3 compact banner + learning step

- Reduced the black announcement banner height and its internal typography/controls.
- Reduced sticky learning stage height from the oversized previous composition.
- Reduced step number, title and illustration scale.
- Reduced vertical gaps around the number, title, media and description.
- Reduced the learning illustration width and height while keeping the same visual concept.
- Reduced body copy size slightly so the complete description remains visible in the same viewport.
- Added matching compact sizing for tablet and mobile breakpoints.
- Kept the centered sticky scroll behavior unchanged.
- Updated cache/version references to 2.18.3.

## 2.18.2 step visuals + language cleanup

- Added a distinct monochrome inline SVG illustration to each sticky learning step:
  - writing / diary,
  - diary exchange,
  - contextual feedback,
  - save and reuse.
- Each illustration changes automatically with its active scroll step.
- Kept the centered number → title → illustration → description hierarchy.
- Made the step visuals responsive and theme-aware through shared UI tokens.
- Removed the remaining English-facing Korean strings:
  - `target language`,
  - Relevance / Human Connection / Active Ownership,
  - Write / Exchange / Understand / Make it your own,
  - UI Components.
- Added localized announcement eyebrow text.
- Updated beta/footer/interface labels in ES/KR.
- Updated Korean theme-toggle labels to native Korean wording.
- Updated cache/version references to 2.18.2.

## 2.18.1 centered sticky learning focus

- Removed the entire left column from the learning-cycle section.
- Removed the cycle kicker, global cycle title, explanatory paragraph, progress bar and 01–04 rail.
- The sticky section now shows only one centered learning step at a time.
- The step number replaces the previous icon.
- Removed the duplicated small number between the icon area and step title.
- Kept scroll-driven transitions through Write / Exchange / Understand / Make it your own.
- Centered title and description on desktop and mobile.
- Simplified responsive behavior for a cleaner mobile sticky experience.
- Updated cache/version references to 2.18.1.

## 2.18.0 sticky learning narrative + UI system alignment

- Replaced the circular SVG learning loop with a scroll-driven sticky storytelling section.
- The section remains fixed while page scroll advances through Write / Exchange / Understand / Make it your own.
- Added a canonical `diarito-progress` bar driven directly by scroll position.
- Added focused-step transitions and clickable 01–04 navigation.
- Added a dedicated mobile layout: compact heading, numeric rail and large focused step.
- Loaded `diarito-system.css` on the public landing.
- Public sections now also use `diarito-section`; page containers use canonical `diarito-container`.
- Public action buttons and header controls now consume canonical `diarito-button` variants.
- Landing semantic variables now alias the UI library theme tokens instead of maintaining a separate light/dark palette.
- Retained page-specific CSS only for composition, marketing layout and scroll interactions.
- Kept the header bottom border and no header top border.
- Updated cache/version references to 2.18.0.

## 2.17.0 circular learning loop

- Hardened the announcement/header boundary so neither the banner nor the header inner can render a top separator.
- Kept the sticky header's single bottom border.
- Replaced the four-card learning loop with a two-column editorial layout.
- Added an SVG circular flow with four directional arc segments and arrowheads.
- Positioned Write / Exchange / Understand / Make it your own around the cycle as HTML nodes rather than boxed cards.
- Added hover/focus interaction so each node activates its corresponding SVG segment.
- Added animated SVG path drawing when the cycle enters the viewport.
- Added a central Diarito loop marker with a subtle rotation interaction.
- On mobile, the SVG collapses into a vertical connected sequence for readability.
- Kept the existing ES/KR copy unchanged.
- Updated public cache/version references to 2.17.0.

## 2.16.0 conceptual mission + social footer

- Restored the sticky header's bottom border and removed its top border.
- Removed the decorative `.landing-kicker::before` line from every public section.
- Rebalanced the hero to give the right-side media surface substantially more width while keeping its height.
- Widened the hero media placeholder to feel more square/horizontal.
- Reworked the three mission principles into conceptual cards with mini visual compositions built from the UI system and Flaticon icons.
- Kept section backgrounds unified and section dividers removed.
- Added a three-level footer:
  - multi-column Diarito / learning / information navigation,
  - social network tiles for Facebook, Instagram, TikTok, X, Threads, email and LinkedIn,
  - copyright and developed-by row.
- Added top borders only to the footer's three structural bands.
- Added full ES/KR footer translations.
- Updated cache/version references to 2.16.0.

## 2.15.0 interactive landing depth

- Repositioned hero floating cards so feedback, saved expressions and exchange no longer visually collide.
- Added thin connector lines from floating cards to the main hero media surface.
- Added Flaticon icons to hero floating cards and the image placeholder.
- Standardized directional UI arrows on `fi fi-rr-angle-double-right`.
- Added Flaticon icon anchors to the three learning principles.
- Added animated underline/hover behavior to principle cards.
- Reworked the learning loop from a flat strip into four bordered interactive steps with icons and double-angle connectors.
- Added Flaticon feedback iconography and row-level hover movement to the human-feedback example.
- Reworked the trust list into interactive bordered cards with Flaticon icons.
- Preserved the monochrome, no-shadow visual system.
- Updated public cache/version references to 2.15.0.

## 2.14.1 landing proportion + section cleanup

- Widened the hero copy column and reduced the visual column so the main headline stays within two lines on desktop.
- Increased the headline width without changing its text.
- Removed alternate section backgrounds; public sections now use the same page background in both themes.
- Removed section top/bottom divider lines.
- Kept only the hero bottom border as the public section divider.
- Moved the header separator to a top border.
- Widened the title side of two-column editorial layouts.
- Bottom-aligned the two columns in mission, human-feedback and trust layouts.
- Widened large section titles so they target a maximum of roughly two lines on desktop.
- Removed the CTA/footer divider lines.
- Updated cache/version references to 2.14.1.

## 2.14.0 landing hero + bilingual/theme interactions

- Rebuilt the public hero using a two-column product-marketing layout inspired by the supplied Preply reference.
- Added a black informational banner above navigation.
- Added header controls for Español / 한국어, Light / Dark theme and Login.
- Added a large hero media placeholder labeled “Reemplazar imagen” plus floating mini feedback/progress/exchange cards.
- Restored the component-library grid matrix treatment behind the public hero.
- Added full Spanish/Korean landing translations. Korean copy stays grounded in the supplied Sowon vision text; Spanish is its faithful translation.
- Standardized public layout around section vertical padding and container horizontal padding.
- Mobile containers now keep at least 2rem padding on each side.
- Added scroll reveals, floating hero cards, hover movement, language-change fades and subtle pointer parallax.
- Added reduced-motion support.
- Added `assets/js/landing.js` for language, theme, announcement and microinteraction behavior.
- Updated public asset/cache versions to 2.14.0.

## 2.13.1 Spanish public landing page

- Translated the complete public landing page to Spanish.
- Updated the document language, page title, meta description, navigation, CTA copy, demo labels, learning principles, learning loop, human-feedback example, trust section and footer.
- Kept the structure and monochrome visual treatment unchanged.
- Updated cache-busting/version references to 2.13.1.

## 2.13.0 public landing page + component library split

- Moved the complete UI component library from `index.html` to `ui-components.html`.
- Replaced the root `index.html` with Diarito's public landing page.
- Added a dedicated monochrome landing stylesheet at `assets/css/landing.css`.
- Landing copy is grounded in the team vision: Learn the language of your life; Relevance; Human Connection; Active Ownership; Write → Exchange → Understand → Make it your own.
- Added public sections for Why Diarito, the learning loop, human feedback and trust.
- Kept the landing monochrome: white, black and neutral grays only, with no shadows or gradients.
- Added a Website link from the UI component library back to the landing page.
- Updated cache-busting/version references to 2.13.0.

## 2.12.0 overlays + advanced social/gamification

Overlay refinements:

- Modal header/body/footer now use the same compact space-4 density as canonical cards.
- Modal headers use the same title hierarchy as other Diarito surfaces and modal footers use a quiet secondary surface.
- Drawer / offcanvas is now a floating rounded Diarito panel instead of a generic full-height white slab.
- Drawer header/body/footer use compact card density.
- Mobile bottom sheet now has a centered desktop preview, edge-to-edge mobile behavior, a clear drag handle and Diarito action rows.
- Added a Product utilities index so safety, grouped search, notifications and the other 2.11 patterns are directly discoverable.

Advanced reusable patterns:

1. Reaction picker with multiple simultaneous reactions and live counts.
2. Reputation card.
3. Leaderboard.
4. Correction voting.
5. Chat / direct messages.
6. Audio player / recorder using MediaRecorder when available.
7. Achievements.
8. XP / level progression.
9. Quests / challenges.
10. Marketplace listings and resource detail modal.

The advanced layer is modular. Core Diary entry, writing and correction surfaces do not depend on gamification or marketplace UI.

## 2.11.0 reusable product utilities

Added 14 reusable Diarito product patterns:

1. Inline text selection toolbar.
2. Correction anchor / highlighted text.
3. Media viewer / lightbox.
4. Media upload queue / reorder.
5. Report / moderation form.
6. User safety actions.
7. Onboarding / multi-step progress.
8. Language selector / language pair.
9. Avatar / photo uploader.
10. Date navigator / diary calendar header.
11. Grouped search results.
12. Notification center composition.
13. Context banner / inline system notice.
14. Mobile bottom sheet.

Generic native-JavaScript behavior was added for text selection, correction anchors, media viewing, media queue ordering/removal, steppers, language swapping, avatar previews, date navigation, grouped search and notification read state. Report/safety/bottom-sheet patterns deliberately reuse the existing Modal, Dropdown and Drawer contracts.

## 2.10.0 compact density pass

- Reduced canonical card header/body/footer padding from space-5 to space-4.
- Reduced documentation showcase padding and showcase-header spacing.
- Compacted feed composer and feed-item vertical rhythm.
- Compacted Notification item and Inline reply composer.
- Compacted Quoted / reposted entry, link previews, file attachment rows and media placeholders.
- Reduced attachment-style title emphasis to smaller typography and medium weight.
- Reduced supporting attachment copy to quieter text sizes/colors.
- Compacted collection rows, draft rows, correction panels, OIO steps and publication warnings where the same density logic applies.
- Preserved primary content hierarchy; the density reduction targets containers and secondary/attached content rather than body copy.

## 2.9.1 diary surface cleanup

- Removed horizontal notebook rules from canonical Diary entry cards.
- Removed the Unified feed experiment / Daily Question comparison from the documentation.
- Entry composer, feed composer, reply composer and generic textarea writing surfaces no longer add a focus ring or accent border while typing.
- Inputs and selects keep their normal focus treatment; this change is limited to writing/text areas.

## 2.9.0 unified Diary entry family

- Diary entry bodies now use the ruled writing treatment that previously made Note cards visually distinct.
- Entry footers use icon + numeric count for likes, comments, corrections, saves and shares.
- Public visibility is implicit; the Community label/icon is removed from Diary entry footers.
- Added an optional private-entry lock indicator for owner-profile contexts.
- Diary entry examples now cover text-only, single-image and multi-image gallery variants.
- Media stays at the end of the entry body; tags sit before media.
- Added a compact gallery layout with a +N overlay for additional photos.
- Daily Question responses now use the same Diary entry card rather than a separate Note card surface.
- Removed Note cards as a standalone documented component; compact Note previews are reframed as Entry previews.
- Legacy Note card CSS remains temporarily for compatibility but is no longer the canonical product surface.

Reusable additions:

```text
diarito-entry-gallery
diarito-entry-gallery__item
diarito-entry-gallery__item--more
diarito-entry-card__privacy
diarito-daily-response-card__question
```

## 2.8.0 visual refinement and mixed-feed experiment

- Reworked OIO into one shared step surface and reused the existing progress component.
- Reused the Quoted / reposted entry language for selected correction text.
- Changed Diary entry / post card documentation to a two-card row with independent heights.
- Added a media-enabled diary entry example.
- Unified Diary entry and Note card title typography.
- Added an experimental mixed feed rather than replacing the existing canonical feed.
- Added a Daily Question response variant that borrows the Note card writing surface while retaining social post metadata and interactions.
- Added a local demo image asset for media examples.

The mixed feed remains explicitly experimental so we can judge whether Daily Question responses deserve a distinct note-like visual treatment before making it canonical.

## 2.7.0 learning-flow and identity refinements

- Entry-card interactions stay on the left while visibility/word-count/edit metadata align right.
- Semantic state text now uses the Tailwind 500 state color in light mode and font weight 500.
- Avatar sizes now include xs, sm, default, lg, xl and profile.
- Avatars support real photos with automatic initial fallback when a photo is missing or fails to load.
- Profile / author header uses the larger profile avatar size.
- Added OIO learning progress.
- Added Human correction composer.
- Added Try Again / rewrite.
- Added Community publication warning.

Reusable additions:

```text
diarito-avatar--xs
diarito-avatar--xl
diarito-avatar--profile
data-diarito-avatar
data-diarito-avatar-image
diarito-oio-progress
diarito-correction-composer
diarito-rewrite
diarito-publication-warning
```

## 2.6.0 interaction patterns for real diary screens

This release keeps the 2.5.0 consolidation work and adds five missing patterns that appear naturally in real Diarito screens:

1. Inline reply composer.
2. Long entry / Read more.
3. Profile / author header.
4. Mention token.
5. Language correction / suggestion.

Additional refinements:

- Button Group sizing now matches the visual rhythm of Tabs more closely while preserving independent `aria-pressed` states.
- Dropzone keeps the canonical surface color on hover and drag-over; interaction is communicated through the border rather than filling the area gray.
- Added generic read-more behavior.
- Added generic removable-token behavior.
- Added demo reply publishing and correction-accept states.

Reusable additions:

```text
diarito-reply-composer
diarito-expandable-entry
diarito-profile-header
diarito-mention-token
diarito-correction
data-diarito-expandable
data-diarito-token-remove
```

## 2.5.0 consolidation and missing product patterns

This release refines existing contracts before adding more UI:

- Button groups now use the same quiet selected-surface language as segmented/tabs, while remaining independently toggleable.
- Input groups and combobox/autocomplete examples now live inside the canonical Forms showcase.
- Dropzones use the standard white surface instead of a gray filled panel.
- Confirmation dialogs use the exact same modal header/body/footer anatomy as regular modals.
- Draft/autosave semantic text uses the Tailwind 500 base colors.
- Both Note Card ellipsis actions now open the reusable portaled dropdown.
- Added generic copy-to-clipboard behavior for existing Input Group copy actions.

Four additional Diarito patterns were added after reviewing the diary/posting workflow:

1. Link preview / embed.
2. Quoted / reposted entry.
3. Share & access panel.
4. Draft entry row.

A real @mention example was added through the existing combobox contract rather than introducing another autocomplete component.

Reusable additions:

```text
diarito-link-preview
diarito-quote-entry
diarito-share-access / diarito-share-person
diarito-draft-list / diarito-draft-row
data-diarito-copy
```

## 2.4.0 Diarito product-language layer

This release adds 15 product-specific patterns without duplicating the primitive system:

1. Entry / post composer.
2. Diary entry / post card.
3. Post action bar.
4. Comment + reply thread.
5. Visibility selector.
6. Mood / check-in selector.
7. Attachment preview / media group.
8. Entry metadata row.
9. Day / date divider.
10. Daily writing prompt card.
11. Draft / autosave indicator.
12. Notification item.
13. Member mini profile.
14. Language practice block.
15. Writing streak / calendar heatmap.

These patterns intentionally compose the existing card, avatar, button, tag, dropdown, segmented-control, spinner, toast and status contracts. The post-action bar also shares its visual contract with the existing feed actions rather than creating a parallel interaction family.

Reusable product-facing class contracts:

```text
diarito-entry-composer
diarito-entry-card
diarito-entry-actions / diarito-entry-action
diarito-comment-thread / diarito-comment
diarito-visibility-selector
diarito-mood-selector / diarito-mood-option
diarito-media-group / diarito-attachment-row
diarito-entry-meta
diarito-date-divider
diarito-prompt-card
diarito-save-state
diarito-notification-item
diarito-member-mini
diarito-language-practice
diarito-streak / diarito-streak-grid
```

## 2.3.0 application-ready component layer

This release adds 15 reusable component families without introducing React, Bootstrap or another UI framework:

1. Toasts / snackbars.
2. Skeleton loaders + spinner.
3. Progress bars.
4. Breadcrumbs.
5. Standalone pagination.
6. Button groups.
7. Input groups.
8. Combobox / autocomplete.
9. File upload / dropzone.
10. Drawer / offcanvas.
11. Popover.
12. Confirmation dialog.
13. Segmented control.
14. Activity / timeline.
15. Advanced table states + bulk selection.

Behavior that is reusable across screens lives in `assets/js/diarito.js`: combobox selection, dropzone state, segmented controls, drawers, popovers, toast creation and bulk-table selection. Demo-only state switching remains in `library-docs.js`.


Core class contracts:

```text
diarito-toast / diarito-toast-region
diarito-spinner / diarito-skeleton
diarito-progress
diarito-breadcrumbs
diarito-pagination
diarito-button-group
diarito-input-group
diarito-combobox
diarito-dropzone
diarito-drawer
diarito-popover
diarito-confirm
diarito-segmented
diarito-timeline
diarito-data-table__bulkbar / diarito-table-state
```

## 2.2.5 page shell, row actions and ruled-note refinement

- Removed the Page shell demo's double horizontal gutter by letting the inner container own the spacing.
- Changed the ruled-note line treatment so the first text line has no horizontal rule above it.
- Added functional row-action dropdowns to all data-table rows.
- Added reusable portaled dropdown support so menus can escape horizontal table overflow.
- Shortened the table primary action from `Add member` to `Add`.
- Added a top border to the sticky documentation navstrip.
- Increased the hero grid from 10px x 10px to 20px x 20px.

## 2.2.4 responsive containers, hero grid and table refinement

- Added a neutral 10px x 10px grid background only to the documentation hero.
- Refactored the core container contract to use inline padding instead of subtractive width/margin spacing.
- Increased the responsive gutter and aligned topbar, hero, sticky navigation, documentation sections and footer bands to the same section/container system.
- Preserved footer horizontal gutters by switching band spacing to `padding-block`.
- Added compact theme-aware scrollbars globally.
- Removed the data table's internal vertical scrollbar; wide tables scroll horizontally only.
- Expanded the demo table to 10 records to reflect the standard 10/25 record page pattern.
- Made the Filter count tag compact without the default tag min-height.
- Switched table pagination to double-angle navigation icons.
- Removed the accidental mobile toolbar gap caused by the desktop flex-basis.

## 2.2.3 header, table filters and ruled-note refinement

- Restored the structural bottom border on the sticky top header/menu.
- Replaced inline toolbar selects with one Filter button before Export.
- Filter opens a modal containing status, role, native-language and learning-language filters.
- Table filter count is surfaced on the Filter action when filters are active.
- Note cards no longer stretch to the height of their sibling.
- Removed the forced note-body minimum height so each card sizes to its own content.
- Fixed ruled-note CSS specificity so horizontal notebook lines render only inside the ruled card body.
- Kept the ruled line rhythm synchronized with the body line-height.

## 2.2.2 note cards and advanced data table

- Note-card variants now render side by side on desktop and collapse to one column on mobile.
- Both note variants use the shared `diarito-card` header/body/footer contract.
- Only the ruled note body receives notebook lines; header and footer remain standard card surfaces.
- Ruled-note line spacing is synchronized with text line-height to keep copy aligned to the writing grid.
- Added a reusable advanced data-table shell with toolbar, search, filters, sticky headers, scrollable body and pagination.
- Added lightweight demo filtering for the table without introducing app/business logic.

## 2.2.1 visual QA refinement

- Removed the sticky-header compositing seam by using the page background directly and dropping the translucent backdrop blur.
- Matched the 16px and 12px radius samples to the same bordered surface style.
- Normalized label-to-control spacing by preventing stretched grid tracks in form fields.
- Made every alert dismissible and kept dismiss-button hover visually unchanged.
- Moved the Actions dropdown to the end of the overlay demo.
- Expanded the activity chart to fill its chart card instead of sitting at an intrinsic SVG width.
- Set mock-window body padding to `0 var(--diarito-space-5)`.
- Added two longer note-card examples: standard contained and ruled notebook.
- Removed the Quick actions pattern from the canonical library.

## 2.2.0 interaction and governance refinement

- Removed the stray sticky topbar/nav line and hid native scrollbars from horizontal tab/navigation rows.
- Simplified icon boxes to one canonical visual style with an optional large size.
- Alert titles and body copy now share the semantic state text role.
- Split tabs and accordion into separate component demos.
- Rebuilt accordion behavior with accessible buttons and smooth reduced-motion-aware transitions.
- Fixed dropdown/tooltip clipping with controlled overlay layers and opt-in card clipping.
- Pricing now uses the same compact elevation as the feed mock window.
- Rebuilt the feed as a scrollable, more realistic demo with a visible composer and temporary posting interaction.
- Added black, gray and semantic tag variants; note tags use the high-contrast dark variant.
- Reworked quick actions with useful supporting copy and a clear hover hierarchy.
- Restored and updated the full governance/rules system from the original Diarito library.
- Rebuilt the footer as three full-width bordered bands.

## 2.1.0 theme and shape refinement

- Light is the default theme and the body canvas is white.
- Dark is implemented through semantic theme tokens using `data-theme="dark"`.
- Theme selection is explicit; the library does not automatically follow the operating system and does not persist a theme preference.
- `DiaritoTheme.get()`, `.set()`, and `.toggle()` provide a tiny native-JS theme API.
- State base colors stay Tailwind 500; state label text uses Tailwind 700 in light theme and lighter contrast-safe tones in dark theme.
- Radius tokens are smaller across cards, controls and documentation surfaces.
- Small is now the default button size; explicit `--md` and `--lg` variants remain available.

### Theme contract

```html
<html data-theme="light">
<html data-theme="dark">
```

Components consume semantic roles such as `--diarito-color-surface`, `--diarito-color-text`, `--diarito-color-control`, and `--diarito-color-action-bg`. New themes should override those roles instead of rewriting component CSS.

## 2.0.1 refinement

- Every library section now shares one centered max-width and the same horizontal margins.
- The showcase is one vertical column instead of a bento grid.
- Lime and purple remain palette tokens but are not applied to library components.
- State colors use Tailwind 500 values: red `#EF4444`, yellow `#EAB308`, green `#22C55E`, blue `#3B82F6`.
- Buttons, badges, chips, statuses and alerts are borderless.
- Cards, tables, form controls and overlays keep borders when they provide real structure.
- Alerts no longer use a left border.

## 2.0.2 documentation refinement

- The documentation canvas now uses a soft gray page background with white bordered showcase cards.
- Topbar navigation is simplified; the sticky section strip is the single library navigation.
- Vertical rhythm is standardized between section intro, showcase cards, and following sections.
- Footer is rebuilt with brand/project links, social-channel examples, and a compact copyright row.
- Footer and library chrome remain neutral; brand colors stay documented but are not used decoratively.

## Visual direction

- White documentation canvas with white bordered content/showcase surfaces.
- Light gray large panels for grouping and feature areas.
- White nested UI surfaces.
- Black / near-black for primary actions and strongest hierarchy.
- Lime `#F1FF9C`, Purple `#CFA8FF`, and Olive `#7E9026` remain brand palette tokens, but the component library stays neutral and does not use them to style generic controls.
- Thin gray borders, sharper radius, restrained shadows.
- Semantic red / yellow / green / blue reserved for state communication only.

The reference screenshots were used as visual inspiration for spacing, neutral hierarchy, large rounded feature panels and nested white UI, not as a pixel-for-pixel copy of another product.

## Kept from previous Diarito versions

- Roboto + Noto Sans KR for UI/body.
- Englebert + Poor Story for display accents.
- Flaticon UIcons Regular Rounded.
- HTML + CSS first.
- Small framework-free JavaScript for generic component interactions only.
- `section` / `container` page composition.
- token -> base -> layout -> components -> patterns -> utilities architecture.

## Structure

```text
index.html
README.md
VERSION.txt
docs/
  CHANGELOG.md
assets/
  css/
    tokens.css
    base.css
    layout.css
    components.css
    patterns.css
    utilities.css
    diarito-system.css
    docs-library.css
  js/
    diarito.js
    library-docs.js
```

## Canonical stylesheet

Product screens should load:

```html
<link rel="stylesheet" href="assets/css/diarito-system.css">
```

`docs-library.css` is only for the component-library showcase.

## Layout contract

Use sections and containers consistently:

```html
<section class="diarito-section">
  <div class="diarito-container">
    ...
  </div>
</section>
```

Useful variants:

```text
diarito-section--compact
diarito-section--flush
diarito-section--soft
diarito-section--dark

diarito-container--sm
diarito-container--md
diarito-container--xl
diarito-container--fluid
```

Composition primitives:

```text
diarito-grid --2 / --3 / --4 / --auto
diarito-stack --xs / --sm / --lg / --xl
diarito-cluster --sm / --between
diarito-split
diarito-reading
diarito-feature-grid
```

## Component rule

Screens compose the shared system. Screens do not redefine it.

If a shared component already exists, do not recreate its radius, color, height, border or hover behavior in a page stylesheet. Add a deliberate variant to the component library instead.

### Buttons

```html
<button class="diarito-button diarito-button--primary">Primary</button>
<button class="diarito-button diarito-button--brand">Brand</button>
<button class="diarito-button diarito-button--secondary">Secondary</button>
<button class="diarito-button diarito-button--ghost">Ghost</button>
<button class="diarito-button diarito-button--accent">Accent</button>
<button class="diarito-button diarito-button--danger">Danger</button>
```

Size / shape modifiers:

```text
diarito-button--sm
diarito-button--md
diarito-button--lg
diarito-button--icon
diarito-button--block
```

## Generic JavaScript

`assets/js/diarito.js` only handles reusable interface behavior:

- dropdown open/close, including portaled row-action menus;
- tabs, accordion and segmented controls;
- combobox filtering/selection;
- file dropzone selection state;
- native `<dialog>` modal open/close;
- drawer / offcanvas open/close;
- popover open/close;
- toast creation/dismissal;
- copy-to-clipboard actions;
- long-entry read-more expansion;
- removable mention/token actions;
- dismissible feedback;
- bulk-table selection;
- Escape handling for reusable overlays.

It contains no authentication, localStorage, API calls, app data, backend or product business logic.

## Future React mapping

React remains out of scope for this phase. Once real screens are visually approved, the mapping should be direct:

```text
.diarito-button          -> <Button />
.diarito-input           -> <Input />
.diarito-card            -> <Card />
.diarito-alert           -> <Alert />
.diarito-feed-item       -> <FeedItem />
.diarito-entry-composer  -> <EntryComposer />
.diarito-entry-card      -> <EntryCard />
.diarito-entry-actions   -> <EntryActions />
.diarito-comment         -> <Comment />
.diarito-reply-composer  -> <ReplyComposer />
.diarito-expandable-entry -> <ExpandableEntry />
.diarito-profile-header  -> <ProfileHeader />
.diarito-mention-token   -> <MentionToken />
.diarito-correction      -> <LanguageCorrection />
.diarito-link-preview    -> <LinkPreview />
.diarito-quote-entry     -> <QuotedEntry />
.diarito-share-access    -> <ShareAccess />
.diarito-draft-row       -> <DraftRow />
.diarito-selection-toolbar -> <SelectionToolbar />
.diarito-correction-anchor -> <CorrectionAnchor />
.diarito-media-viewer      -> <MediaViewer />
.diarito-media-queue       -> <MediaQueue />
.diarito-report-form       -> <ReportForm />
.diarito-safety-actions    -> <SafetyActions />
.diarito-stepper           -> <OnboardingStepper />
.diarito-language-pair     -> <LanguagePair />
.diarito-avatar-uploader   -> <AvatarUploader />
.diarito-date-nav          -> <DateNavigator />
.diarito-search-results    -> <GroupedSearchResults />
.diarito-notification-center -> <NotificationCenter />
.diarito-context-banner    -> <ContextBanner />
.diarito-drawer--bottom    -> <BottomSheet />
.diarito-reaction-picker   -> <ReactionPicker />
.diarito-reputation-card   -> <ReputationCard />
.diarito-leaderboard       -> <Leaderboard />
.diarito-correction-vote   -> <CorrectionVote />
.diarito-chat              -> <ChatThread />
.diarito-audio             -> <AudioRecorderPlayer />
.diarito-achievement       -> <AchievementCard />
.diarito-level-card        -> <LevelProgress />
.diarito-quest-board       -> <QuestBoard />
.diarito-market-card       -> <MarketplaceCard />
.diarito-collection-item -> <CollectionItem />
```

React should implement this approved component contract rather than invent a second visual system.
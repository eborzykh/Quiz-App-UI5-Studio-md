
# Visual Design

## Purpose and Authority

This document is authoritative for visual style, shared visual patterns, and background-image art direction.

## Design Direction

The design combines dark backgrounds with restrained cyan illuminated accents and occasional warm amber highlights.

## Shared Visual Patterns

Use these treatments across the application without changing structure, placement, dimensions, or behavior defined in [UI_SPEC.md](./UI_SPEC.md).

### Typography

- Use OpenUI5 theme typography as the default.
- Establish hierarchy through weight, size, and spacing rather than decorative fonts.
- Use muted secondary text for metadata and supporting labels.
- Never truncate meaningful text, labels or captions.

### Cards and Panels

- Use dark, translucent blue surfaces over background artwork.
- Apply a subtle cyan border, small radius, and soft shadow.
- Keep content padding compact and consistent.
- Use opaque or highly opaque surfaces when transparent artwork would reduce text contrast.

### Buttons

- Use the standard OpenUI5 emphasized-button structure.
- Apply the shared cyan illuminated treatment to emphasized actions.
- Preserve visible focus, hover, pressed, and disabled states.
- Keep labels visible; do not replace button text with icons alone.

### Dialogs

- Use the shared dark dialog surface and treatment.
- Keep header and footer opaque.
- Apply decorative artwork only to the dialog body, with a dark overlay where necessary.
- Preserve standard OpenUI5 input backgrounds and control states.

### Icons and States

- Use standard SAP icon-font glyphs for documented icon assets.
- Apply the Color section's semantic roles consistently.
- Pair status icons and colors with visible text; color alone must not convey meaning.

### Horizontal Card Tracks

- Implement each collection as an independent full-width horizontal `sap.m.ScrollContainer` containing a non-wrapping `sap.m.HBox` of fixed-width, non-shrinking `sap.f.Card` controls.
- Each track scrolls independently from every other track.
- Enable horizontal touch, pointer, trackpad, and supported horizontal or shift-wheel scrolling; disable vertical scrolling.
- Show multiple cards when space allows; keep additional cards reachable by scrolling.
- Do not use automatic rotation, pagination, or previous/next slide buttons.
- Keep the scroll viewport transparent so it inherits the parent section background.
- Use a thin, visible scrollbar with a dark translucent track and subdued cyan thumb; never use a bright default scrollbar.
- Wrap each scroll container in a positioned, overflow-hidden viewport; render non-interactive gradient overlays at its left and right edges so trimmed card content fades into the parent section background.
- Keep fade overlays above the cards but below interactive content, and set them to `pointer-events: none`.
- Show the left fade only when `scrollLeft > 0`.
- Show the right fade only when `scrollLeft + clientWidth < scrollWidth`.
- Hide both fades when all cards fit; hide the fade for any side where the card edge is fully visible.
- Keep cards in one row with consistent width, spacing, radius, borders, and readable content.
- On narrow screens, reduce the number of visible cards rather than shrinking them below readable width.

## Color

Use semantic roles rather than assigning similar colors independently in individual views.

| Role | Reference value | Usage |
|---|---:|---|
| Page background | `#040D19` to `#0B1C2C` | Deep navy gradient and image fallback |
| Shell background | `#061521` | Page headers, footers, and dialog chrome |
| Surface background | `rgba(30, 69, 92, 0.96)` to `rgba(6, 25, 40, 0.96)` | Cards, panels, question surfaces, result surfaces |
| Surface muted | `rgba(8, 29, 46, 0.92)` | Secondary or less prominent containers |
| Overlay dark | `rgba(3, 13, 23, 0.72–0.93)` | Text-safe area over background artwork |
| Border | `rgba(111, 209, 242, 0.36)` | Cards and themed surfaces |
| Border subtle | `rgba(119, 221, 245, 0.14–0.18)` | Dividers and secondary separators |
| Primary accent | `#75E7FF` / `#55E8FF` | Highlights, focused controls, selected indicators, icons |
| Accent strong | `#28C9E7` to `#7BEEFF` | Progress indicators and illuminated emphasis |
| Warm accent | `rgba(211, 166, 112, 0.42)` | Shell borders and restrained atmospheric detail |
| Primary text | `#EDFAFF` | Headings and high-priority text |
| Secondary text | `#B7D1DC` to `#BFD5DC` | Metadata, labels, supporting text |
| Button text | `#FFFFFF` | Text on emphasized buttons |
| `Positive` | `#90E7AD` | Correct, completed, mastered, or passed states |
| `Improved` | `#C6F2D1` | Improved states, lighter positive color |
| `Negative` | `#FFB4A9` | Incorrect, failed, destructive, or required-error states |
| `Neutral` | `#BFD5DC` | Unanswered or informational states |
| Warning | `#FFDC9B` | Warnings, unanswered states, and time-sensitive information |
| `Focus and glow` | `rgba(85, 232, 255, 0.30–0.40)` | Focus visibility and restrained illuminated effects |

Color Usage Rules:

- Prefer semantic roles over copying exact values into individual components.
- Do not introduce a new color when an existing role communicates the same meaning.
- Keep positive, negative, and warning colors paired with text or an icon.
- Apply a dark overlay where background artwork reduces text contrast.
- Preserve OpenUI5 semantic colors for native controls and MessageStrips when overriding the theme would reduce usability.
- Background-specific colors must remain within the shared palette unless the associated artwork brief explicitly requires a variation.

## Background Artwork Direction

### Creation Checklist

Rules for creating or changing artwork:

1. Check that each asset in the table exists at its specified path.
2. Search the app's XML and CSS for references to that asset.
3. If it exists and matches its intended role, inspect and reuse it. 
4. If it is missing and the requested task includes rebuilding the artwork, create original artwork for that asset. 
5. If an asset exists but appears incorrect or needs replacement, preserve the original and ask before overwriting it.
6. If an approved image-generation capability is unavailable, report which asset is missing rather than claiming the artwork has been created.

| Asset | Path | 
|---|---|
| `Welcome-background` | `webapp/images/welcome-background-generated.png` | 
| `Welcome-hero` | `webapp/images/welcome-hero.svg` | 
| `List-background` | `webapp/images/list-background.svg` |
| `Details-background` | `webapp/images/details-background.svg` |
| `Play-background` | `webapp/images/play-background.png` |
| `Result-background` | `webapp/images/result-background.svg` |
| `Backend-unavailable-background` | `webapp/images/backend-unavailable-background.png` |

Critical rules for newly created assets:

- Create only original artwork.
- Do not reproduce identifiable movie frames, characters, or logos.
- Do not use placeholder imagery or copy existing third-party artwork.
- Do not generate a duplicate or overwrite existing assets.
- Do not include readable text, logos, interface controls, recognizable spacecraft, or identifiable characters. 
- Do not include people, silhouettes, hands, clothing, or personal belongings.
- Do not include animals, trees, plants or other natural elements.
- Avoid horror imagery, explosions, damage, strong lens flare, or excessive smoke.
- Avoid overly busy compositions that distract from the main content areas.

### Dialog Background Layering

Apply dialog-specific artwork only to the dialog body:

- Keep the dialog header and footer opaque using the shared dialog surface and shell colors.
- Keep form labels, inputs, selects, validation messages, and focus indicators above the artwork.
- Apply a dark overlay behind form content when needed to preserve contrast.
- Keep artwork detail concentrated toward the outer or upper-right edges; the main form area must remain a quiet, low-detail region.
- Preserve standard OpenUI5 input backgrounds and control states.
- On phones, retain the artwork's focal detail only when the form remains readable; prioritize form usability over the image.
- Do not apply artwork to native MessageBoxes or dialogs without an explicit background assignment in this document.
- If background asset is not explicitly assigned then use only relevant background color from this document.

### Creation Direction

**`Welcome-background`**

Create an original, atmospheric interior of a futuristic space observatory.
Use curved dark-metal architecture, a large panoramic window, and a quiet view of deep space. Place architectural detail and a softly illuminated circular floor feature mainly on the right side. Keep the overall scene subdued so the Welcome page's cards and text remain the focus.

Use deep navy and blue-gray tones, with sparse cool-blue light and restrained amber architectural accents. Keep the left and central areas visually calm; avoid bright focal elements directly behind page content. 

Reference composition: 
- Wide, approximately 4:3 (current asset: 1448 × 1086 pixels). 
- The image fills the page background using `cover`, positioned toward the bottom. 
- Ensure important architecture remains recognizable when the image is cropped for narrower screens.

**`Welcome-hero`**

Show a large blue planet toward the right, with a small spacecraft and a subtle cyan route or light trail with waypoints leading toward it. Keep the left third dark and low-detail as a text-safe area. Do not use framing; the planet and spacecraft should remain secondary to the Welcome heading and supporting text.

Reference composition: 
- Very wide, approximately 3.8:1 (current asset viewBox: 1600 × 420). 
- The image fills the hero panel using `cover`. 
- On narrow screens, shift the crop toward the right to retain the planet while keeping the text area legible.

**`List-background`**

Create an original, atmospheric space charting chamber representing choice and exploration. The scene should suggest that several knowledge journeys are available, allowing the user to select one from the quiz list.

Show a wide futuristic observatory window looking onto a star field with several distant planets of different sizes, colors, and positions. Use subtle cyan orbital paths, route lines, and small navigation markers to branch from a shared foreground point toward the planets. The routes should imply multiple possible directions rather than a single correct route.

Keep the planets and most route activity toward the upper and outer areas of the composition. Preserve a calm, dark, low-detail region behind the search, filters, and quiz cards so that changing card counts do not conflict with the artwork.

Use deep navy, charcoal, blue-gray, and teal tones, with restrained cyan illumination and occasional amber navigation accents. Keep the planets subdued and distant; none should dominate the scene or visually imply a recommended quiz. Curved dark-metal architecture and a subtle reflective floor should connect the scene to the shared observatory environment.

Reference composition:
- Wide, approximately 4:3.
- Fill the page background using `cover`, positioned toward the upper center.
- Preserve the branching routes and at least two planets in narrow-screen crops.
- Keep the central and lower areas quiet enough for the quiz-list controls and cards.

**`Details-background`**

Create an original, atmospheric observatory view focused on one complete star system, representing inspection and preparation before beginning a quiz.

Show a single dominant star toward the bottom-left portion of the composition, with a small number of clearly separated planets following restrained orbital paths around it. The system should feel organized and understandable at a glance, like a detailed overview of one selected destination rather than a choice among many destinations.

Keep the orbital system and brightest star detail around the outer and upper edges. Preserve a calm, dark, low-detail region behind the quiz title, primary actions, clone card, part selection, and progress panel. The central composition should remain open enough to support the page's chart and detailed progress counts without competing with them.

Use deep navy, charcoal, and blue-gray architecture with soft cyan orbital illumination and restrained amber accents around the star. Curved observatory framing, a subtle reflective floor, and sparse distant stars should connect the scene to the shared visual world. The star may be warm and noticeable, but it must not suggest passed or failed progress through dominant green or red lighting.

The scene should communicate clarity, structure, and readiness: one quiz, its components, and its available routes are being examined before the journey begins. Avoid the unresolved deep-space mood and the final-arrival mood.

Reference composition:
- Wide, approximately 4:3.
- Fill the page background using `cover`, positioned toward the upper center.
- Preserve the central star and at least two orbiting bodies in narrow-screen crops.
- Keep the main content column and progress area visually quiet.

**`Play-background`**

Create an original, atmospheric observatory console chamber that conveys deep thinking and exploration of the unknown. The scene should feel quiet, focused, and contemplative, supporting concentration on one question at a time.

Show a futuristic spacecraft observatory looking into deep space. The view should be dark and immense, with distant stars, subtle nebula haze, and a small, uncertain point of light or unexplored celestial formation far ahead. Do not present a clearly visible destination; uncertainty and discovery should define the scene.

Use curved dark-metal architecture and restrained console-like silhouettes around the edges of the composition. Keep these details abstract and inactive so they cannot be mistaken for application controls. A faint cyan navigation arc may suggest an open route, but it should fade into darkness without showing a final arrival point.

Use deep navy, charcoal, blue-gray, and teal tones, with subdued cyan illumination and restrained amber architectural accents. Apply soft atmospheric depth and minimal reflections rather than bright highlights or active spacecraft effects.

Keep the central and top-central areas visually quiet and low-detail as a text-safe region for the question, possible answers, feedback, and actions. Place the deepest-space view and atmospheric focal details toward the bottom edges, left and right sides of the composition.

Reference composition: 
- Wide, approximately 4:3. 
- Fill the page background using `cover` and position the crop toward the lower center. 
- The central text-safe region must remain stable across desktop, tablet, and narrow screen layouts.

**`Result-background`**

Create an original, cinematic observatory interior conveying that the spacecraft has reached its destination. Preserve the established space-observatory visual language while giving the scene a more open, resolved, and calm atmosphere than the Question page.

Show a broad panoramic window overlooking a blue planet at a settled, final approach. The planet should fill a significant portion of the right-side view, with a clear illuminated horizon, sparse stars, and a subtle orbital path arriving at a stable point. Include a quiet landing or docking structure in the distance, but do not show active motion, urgency, or people.

Use deep navy and blue-gray architectural surfaces with soft cyan illumination, pale atmospheric light, and restrained amber accents. Curved dark-metal framing, a reflective floor, and gentle horizon reflections should suggest the journey has ended and the user is now reviewing the outcome.

Keep the upper and central areas visually quiet and low-detail so the score, passed/failed banner, and statistics remain readable. Place the destination planet and orbital focal details toward the right and edges of the composition. Lower visual detail may support the longer question-analysis list without competing with it.

The artwork must remain emotionally neutral until the application displays the result. Do not use dominant green, red, celebratory, or failure lighting; the background must work equally well for passed and failed sessions.

Reference composition: 
- Wide, approximately 4:3. 
- Fill the page background using `cover`, preserving the planet and arrival focal point in desktop and narrow screen crops.

**`Backend-unavailable-background`**

Create an original, atmospheric interior of a futuristic spacecraft. Depict a large curved observation window with a blue planet, sparse stars, and a distant spacecraft or station visible beyond it. Place the spacecraft's sealed control-room door on the right side of the composition.

The door should have a heavy angular frame, dark brushed-metal surfaces, an inactive access panel, and a narrow amber light leaking through its seam. Use the empty corridor and locked entrance—not a person—to communicate temporary disconnection, isolation, and the possibility of restoring access. The scene must remain calm and technically sophisticated rather than alarming or dystopian.

Use deep navy, charcoal, blue-gray, and teal tones, with subtle cyan window and floor illumination and restrained amber architectural accents. Include reflective floor surfaces, curved spacecraft framing, and soft atmospheric haze. Keep the left side and lower-left area visually quiet and dark, with minimal detail, as a text-safe area for the backend-unavailable status panel and retry action.

Reference composition: 
- Wide, approximately 3:2. 
- Fill the page background using `cover`, with the main door and access panel retained toward the right. 
- On narrow screens, shift the crop toward the right so the sealed door remains visible without obscuring the status content.

## Icon Direction

Rules for selecting and using icons:

- Prefer standard SAP icon-font glyphs over custom illustrations.
- Use icons to reinforce a label or action; do not rely on an icon alone when the control's meaning is not already familiar.
- Reuse one icon consistently for the same concept across cards, actions, and dialogs.
- Keep icon styling aligned with the shared theme: restrained cyan accents for normal informative icons, with standard semantic colors for status.
- Decorative card and metric icons must not add duplicate screen-reader announcements when their adjacent text communicates the same meaning.
- Do not place icons over background-image focal points.

### Action Icons

| Asset | Visual meaning | Recommended SAP icon |
|---|---|---|
| `Browse-Quiz-Library-icon` | Library, catalog, or collection | `sap-icon://list` |
| `Create-Quiz-with-AI-icon` | Creation or generation | `sap-icon://create` |
| `Create-Quiz-with-Trivia-icon` | Database-backed content | `sap-icon://database` |
| `Clone-Quiz-with-AI-icon` | Duplicate an existing quiz | `sap-icon://duplicate` |
| `Backend-unavailable-icon` | Lost or unavailable connection | `sap-icon://disconnected` |

### Supporting Icons

| Asset | Visual meaning | Recommended SAP icon |
|---|---|---|
| `Mastered-progress-icon` | Successfully achieved | `sap-icon://target-group` |
| `Completed-progress-icon` | Completed milestone | `sap-icon://complete` |
| `Needs-practice-icon` | Retry or improve | `sap-icon://refresh` |
| `Achievement-icon` | Award or badge | `sap-icon://badge` |
| `Practice-mode-icon` | Start or play | `sap-icon://play` |
| `Exam-mode-icon` | Scheduled or timed assessment | `sap-icon://calendar` |
| `Locked-achievement-icon` | Achievement is not yet unlocked | `sap-icon://locked` |
| `Unlocked-achievement-icon` | Achievement has been unlocked | `sap-icon://unlocked` |
| `Additional-actions-icon` | More available options | `sap-icon://overflow` |
| `Add-or-create-item-icon` | Add to the collection | `sap-icon://add` |

## Design Application

### Welcome Page

Surface:
- Full page

Assets:
- Full-page background: `Welcome-background`
- Welcome header or hero panel: `Welcome-hero`

#### Quick Actions

Icon applications:

| Context | Icon asset | Placement and usage |
|---|---|---|
| Browse Quiz Library quick-action card | `Browse-Quiz-Library-icon` | Display in the card header next to the card title. |
| Create Quiz with AI quick-action card | `Create-Quiz-with-AI-icon` | Display in the card header next to the card title. |
| Create Quiz with TRIVIA quick-action card | `Create-Quiz-with-Trivia-icon` | Display in the card header next to the card title. |

Icon treatment:
- Use the shared `Focus and glow` accent for quick-action and informative icons.
- Preserve visible text labels and button text next to the icons.

#### Continue Learning

Horizontal card tracks:
- Apply the `Horizontal Card Tracks` pattern.

#### Recommended for You

Horizontal card tracks:
- Apply the `Horizontal Card Tracks` pattern.

#### Progress Summary Section

Use one rounded dark navy surface with a subtle cyan border and glow.

Keep all content in one row:
- Progress Summary Section title and metric for each category separated by subtle vertical cyan-gray dividers.
- Place each metric as `icon - emphasized number - label`. 
- Align the number and label on the same visual baseline.

Display one compact, full-width dark surface with all content kept in a single horizontal row:
- Use cyan-white title/numbers, brighter blue-gray labels, and thin muted cyan-gray dividers. 
- Do not add horizontal scrolling; reduce spacing and icon/text scale on narrow screens to preserve the single row.
- Each metric area contains its circular semantic icon, emphasized number, and label.
- Do not add individual metric backgrounds.

Icon applications:

| Context | Icon asset | Placement and usage |
|---|---|---|
| Mastered progress metric | `Mastered-progress-icon` | Display beside the mastered metric value and label. |
| Completed progress metric | `Completed-progress-icon` | Display beside the completed metric value and label. |
| Needs practice progress metric | `Needs-practice-icon` | Display beside the needs-practice metric value and label. |

#### Achievements

Icon applications:

| Context | Icon asset | Placement and usage |
|---|---|---|
| Achievement rows | `Achievement-icon` | Display at the start of each achievement row. |
| Locked achievement status | `Locked-achievement-icon` | Display with the visible Locked status indicator. |
| Unlocked achievement status | `Unlocked-achievement-icon` | Display with the visible Unlocked status indicator. |

### Quiz List

Surface:
- Full page

Asset:
- `List-background`

Icon applications:

| Context | Icon asset | Placement and usage |
|---|---|---|
| Quiz creation actions menu | `Add-or-create-item-icon` | Display on the header menu button that opens the quiz creation actions. |

### Quiz Details

Surface:
- Full page

Asset:
- `Details-background`

Icon applications:

| Context | Icon asset | Placement and usage |
|---|---|---|
| Practice mode action | `Practice-mode-icon` | Display with the Practice action. |
| Exam mode action | `Exam-mode-icon` | Display with the Start Exam action. |
| Clone Quiz with AI card | `Clone-Quiz-with-AI-icon` | Display in the clone card header next to the card title. |
| Additional actions menu | `Additional-actions-icon` | Display on the overflow action that opens the publishing context menu. |

Icon treatment:

- Keep action icons visually subordinate to the associated visible button text.

#### Progress Section

Present learning progress as a calm, compact dark-surface panel within the Details page.

- Show a donut chart with four clearly separated segments:
  - Correct — `Positive` color.
  - Improved — `Improved` color.
  - Incorrect — `Negative` color.
  - Unanswered — `Neutral` color.
- Place the completion percentage prominently in the chart center, with a small `Completed` label beneath it.
- Display Usage.Percentage from the active data source: backend in live mode or in-memory demo data in Demo Mode. Do not recalculate it in the chart.
- Beside the chart, show one row for each category with:
  - A small color indicator matching the corresponding donut segment.
  - The category label.
  - The numeric count aligned consistently.
- Show `Total questions` as the final row with stronger text emphasis.
- Use subtle cyan-gray separators with low opacity; avoid bright white dividers.
- Keep the chart and breakdown visually balanced, with generous spacing and no unnecessary decoration.
- Stack the chart above the breakdown on narrow screens while preserving the same hierarchy and color mapping.
- Do not animate the chart or introduce dominant glow effects.

### Play Quiz

Surface:
- Full page

Asset:
- `Play-background`

Use the centered shared content column with a maximum width of approximately `75ch`.

Display the question as prominent, left-aligned text and separate it from the answer list with a subtle divider.

Style each answer as a full-width row with:
- Dark translucent background.
- Thin cyan border.
- Rounded corners.

### Quiz Results

Surface:
- Full page

Asset:
- `Result-background`

### No Backend Connection Page

Surface:
- Full page

Asset:
- `Backend-unavailable-background`

Icon applications:

| Context | Icon asset | Placement and usage |
|---|---|---|
| Backend-unavailable status panel | `Backend-unavailable-icon` | Display beside or above the visible connection-unavailable message. |

Icon treatment:

- Use the icon together with the visible status message; never use it as the only error indication.
- Keep the icon in the text area of the background.
- Preserve the retry action as a text-labelled button with a visible focus state.
# Changelog

## 0.2.3 — 2026-12-15

Native popup colours now strictly follow the running DSH 0.3.0-rc.2 theme
(`@deepseek-ai/dsh-client-ui-theme/src/styles/design-platform.css`).

### Native popup
- Removed `NSVisualEffectView` vibrancy: the card is flat-painted by
  `QBCardBackgroundView` with DSH `bg-layer-1` (light `#FFFFFF`, dark
  `#232324`) plus a 0.5 pt `border-l2` hairline, so the desktop no longer
  tints it.
- Replaced every AppKit semantic colour with DSH tokens (light / dark):
  - surfaces: input well `bluish-60 → bluish-75` / `bluish-900 → bluish-950`;
    pills `interactive-bg-hover → interactive-bg-active`.
  - text: `label-primary` `#0F1115` / `#F9FAFB`; `label-secondary`
    `#61666B` / `#CFD3D6`; `label-tertiary` `#81858C` / `#ADB2B8`.
  - primary Send button: DSH monochrome `button-primary-fill` (light
    near-black with white text, dark near-white with `#0F1115` text) instead
    of system accent blue; hover/pressed `bluish-750/800` / `bluish-100/200`;
    disabled `button-primary-dimmed` `#EBEEF2` / `#43454A` + tertiary text.
  - states: error `red-600` / `red-400`; success `green-500`; on-color white.
- `QUICKBAR_APPEARANCE=light|dark` forces the palette for visual checks.
- `--interaction-test` now asserts the exact light/dark DSH token values;
  `native/check.sh` updated (66 checks pass). Rebuilt the universal binary.

## 0.2.2 — 2026-12-15

Native popup visual refresh ("Airy Composer") and the rounded-corner shadow fix.

### Native popup
- Fix square corners showing behind the rounded card: the `NSVisualEffectView`
  is now a subview of a layer-backed clipping `NSView` (20 pt radius,
  `masksToBounds`) that is the window's content view, so both the backdrop and
  AppKit's window shadow follow the rounded shape.
- More breathing room: card 640 → 720 pt, corner radius 16 → 20, padding
  20/16 → 28/24, section gap 12 → 16; selector pills 26 → 32 pt tall with
  wider proportions and 14 pt inner padding; model pill shows just the model
  name (provider becomes the menu subtitle + tooltip).
- Input promoted to the visual hero: 13 → 15 pt with 3 pt line spacing,
  minimum height 44 → 88 pt (auto-grows to 5 lines then scrolls), radius
  10 → 14, softer fill.
- Footer/action row: 32 pt tall, send pill 78×32 pt, softer disabled fill;
  separator 8 pt above the footer; error row spacing increased.
- `--interaction-test` and `native/check.sh` updated for the new geometry and
  the clipped-container check; all 65 checks pass.

## 0.2.1 — 2026-12-15

Compatibility release for DeepSeek Harness 0.3.x (verified on 0.3.0-rc.2).

### Client
- Model catalog now comes from the `models` Remote namespace
  (`ctx.remote.models.catalog()`, injected as `remote.models`) instead of the
  removed `remote.session.modelCatalog()`. Group/model/reasoning shapes are
  unchanged, so the picker and selection normalization work as before.

### Packaging
- `engines.dsh` widened to `>=0.2.1-rc.2 <0.4.0-0`.
- `@deepseek-ai/dsh-typert-protocol` peer dependency widened to `<0.4.0-0`.

## 0.2.0 — 2026-11-04

Interaction and reliability pass on the native quick-input popup.

### Native popup
- Multi-line input (`NSTextView`): grows to 5 lines then scrolls; Enter sends,
  Shift+Enter adds a newline, IME composition is never submitted mid-word.
- Toggle: the global hotkey opens the popup, pressing it again closes it (draft
  kept); Esc clears and closes; clicking outside closes and keeps the draft.
- Transient focus grabs (IME candidate windows, clipboard-history pickers) no
  longer close the popup; only switching away from the app does.
- `⌘V` image paste actually reaches the field (the helper now installs an Edit
  menu, because a menu-bar-less accessory app never gets the paste key
  equivalent). Up to 4 images, 72×72 previews that show the whole image,
  hover-to-remove, and a transient “已添加图片 N/4” confirmation. The footer
  “⌘V 粘图” hint is also a clickable manual paste path.
- Sending lifecycle: sending / sent / inline error, acknowledged by the host
  over stdin (`SUBMIT_OK` / `SUBMIT_FAIL`), with actionable messages instead of
  a bare timeout.
- Visual pass per `native/DESIGN.md`: material card, 16 pt radius, one soft
  shadow, no borders, pill selectors, accent send pill, 13 pt input on a darker
  fill (no focus ring), semantic AppKit colors, 180/120/150 ms motion, drag
  position remembered per display.

### Host and client
- Images travel from the popup through `submit` events and `pendingSubmit`;
  `fireSubmit` no longer raises the window — the client raises it after the
  prompt is accepted (`raiseWindow()`), and reports the outcome
  (`reportSubmitResult()`).
- A submit is bounded by an explicit ack watchdog, and lines over the protocol
  cap are answered with an error instead of being dropped.
- In-app `⌘⇧K` overlay: registered as a real shortcut command through the
  Harness Shortcut Service, so it works on desktop (native keyboard bridge) and
  appears in Settings → Shortcuts where it can be rebound.
- First-run guidance, hotkey-conflict notices, auto-scroll to the sent message,
  and a settings page polished to the same design language.

### Docs
- New developer docs under `docs/dev/` (architecture, native protocol, popup
  decisions and pitfalls, testing recipes, release checklist) plus
  `DEVELOPMENT.md`; the stale `HOST_NOTES.md` was folded into them.
- Repository moved to the dedicated workspace layout
  `plugins-workspace/plugins/dsh-quickbar`.

## 0.1.0 — 2026-11-03
- First public version: global hotkey (`⌘⇧Space`), native popup with workspace /
  model / reasoning-effort pickers, in-app overlay with image paste and file
  attachments, settings page.

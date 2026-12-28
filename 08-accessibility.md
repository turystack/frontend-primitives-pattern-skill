# Accessibility — the unit's obligations

**Concept.** Accessibility fails in the app, but it is **fixable in the
primitive**. A `Button` that has no channel for an accessible name produces one
violation per consumer; the same button with a required name prop produces zero,
forever. This section is the set of obligations a primitive carries so the app
cannot get it wrong — the app-side composition rules live in
`turystack-frontend-pattern` › `08-accessibility.md`.

**Rules defined here:** `AXS-1` · `AXS-2` · `AXS-3` · `AXS-4` · `AXS-5` ·
`AXS-6` · `AXS-7` · `AXS-8` · `AXS-9` · `AXS-L1` — the law is the *Invariants*
table below; every ❌ item cites the id it violates.

## 🌐 Generic pattern

**Concept.** Everything below follows from one idea: the primitive is the last
place a rule can be enforced by construction. Above it, every rule is a
convention someone has to remember.

**Pattern.** Each obligation is either a **type that refuses** the wrong usage,
or **behavior the component performs** so the consumer does not have to.

The obligations are the same on the phone. VoiceOver and TalkBack replace the
screen reader, a tap replaces hover, Dynamic Type and the font scale replace
browser zoom, and most of the work comes free from the system component the
primitive wraps (`CPS-1`) — as long as the wrapper does not take it away.

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| AXS-1 | Every interactive primitive has a name channel, and an icon-only mode makes it **required by the type** — not by documentation. | One name channel — the accessibility label / content description — and an icon-only control takes a non-optional `label` in its initializer (`TuryIconButton(icon:label:…)`), so it does not build without one. | `gate:name-channel` |
| AXS-2 | Every state the component shows visually is also exposed to assistive technology: `disabled`, `loading`, `selected`, `expanded`, `invalid`. A visual-only state does not exist for a screen reader. | The same five states, as traits / semantics: not enabled, a busy or progress value, the selected trait / `selected`, expanded or collapsed, the error read with the field; a role where the system gives one (`.isHeader`, `Role.Button`). | `test:state-exposed` |
| AXS-3 | The focus indicator is part of the component's styles and is never removed. A component that hides focus to look cleaner is broken for keyboard users. | The system's focus (VoiceOver / TalkBack cursor, a hardware keyboard, Switch Control) is never suppressed; a ring the kit draws on a chosen option stays `primary`. | `grit:no-outline-none` |
| AXS-4 | Overlay behavior — focus trap, initial focus, restore on close, dismiss on Escape — is delegated to the headless primitive and never re-implemented by hand (`CPS-1`, `CPS-L3`). | Delegated to the system presentation — `.sheet`, `.confirmationDialog`, `Menu`, `ModalBottomSheet`, `AlertDialog` — which moves accessibility focus in and back and dismisses on the system gesture; never a hand-built overlay (`CPS-7`). | `grit:no-manual-focus` |
| AXS-5 | When a primitive can be blocked with a reason, it provides the reachable channel for that reason itself: a `disabled` control takes no focus and fires no pointer event, so the component blocks with `aria-disabled` instead, keeps the control in the tab order, opens the reason on hover and focus, and binds it as the accessible description. A `Protected` region above it publishes a reason and a wait the control reads; the control's own reason wins. | `disabledReason` **looks disabled and stays tappable and focusable**: the action never runs, a tap opens the reason (a compact popover on iOS, a persistent plain tooltip — Material `PlainTooltip` — on Android; a menu item instead dims and shows the reason as its second line), and the reason is in the accessibility **label** ("<label>, <reason>", value "Unavailable") — not only a hint, which a user can turn off. `loading` wins over a reason. `TuryProtected` publishes reason and loading through `\.turyProtection` / `LocalTuryProtection`. | `test:denial-visible` |
| AXS-6 | Motion declared in the component's variants has a reduced-motion counterpart in the same place. | Motion is skipped under **Reduce Motion** (iOS `accessibilityReduceMotion`) and under **animator scale 0** (Android, `rememberAnimates()` / `TuryMotionSettings.animates(scale)`), decided where the motion is declared. | `gate:reduced-motion` |
| AXS-7 | Every interactive target has a **minimum hit area** — the design system's token minimum on the web (read as 44 px on a surface touched on a phone, never under 24 × 24 px), **44 × 44 pt on iOS, 48 × 48 dp on Android** — even when what is drawn is smaller; the area grows around the drawing without moving the layout. The screen's side of the same numbers is `turystack-frontend-pattern` › `RSP-4`. | `TurySize.touchTarget` (44 pt / 48 dp): iOS a `frame(minWidth:minHeight:)` with a `contentShape`, Android the M3 minimum interactive size. A system control whose own height is smaller (the 32 pt segmented control) keeps the system's, declared in the contract (`CPS-6`). | `manual` |
| AXS-8 | Text follows the user's **text size** to the largest setting the platform offers, and the value, date and status a component shows are never clipped or truncated by it: the label wraps, the row grows, the layout reflows. The screen's side is `turystack-frontend-pattern` › `ACC-9`. | iOS: every type token scales with **Dynamic Type** up to the largest accessibility size (AX5); Android: with the **font scale** up to the system's largest. At those sizes a Button's label takes two lines, a row stacks, an amount or a status wraps instead of ending in "…". A component pins a size (`dynamicTypeSize`) only where the contract says why. | `manual` |
| AXS-9 | Colour contrast is measured as numbers, not judged by eye: **4.5:1** for text and its background (small text included; 3:1 only for large text — 18 pt, or 14 pt bold), **3:1** for non-text — a control's boundary, a focus ring, a state indicator, an icon that carries meaning — in both light and dark. | Same thresholds on both platforms, measured against the theme's tokens in both schemes in the `Appearance`/`Spec` tests. Text over a tone's tint uses the strong token (the tone itself is under 4.5:1 there); text on a solid fill uses the tone's foreground. 11 pt is not large text. | `manual` |
| AXS-L1 | Icons rendered inside a primitive are decorative by default (`aria-hidden`); the accessible name comes from text or from the name prop, never from the icon. | Decorative icons are hidden from VoiceOver / TalkBack (`.accessibilityHidden(true)`, `contentDescription = null`); the name is the control's label. | `grit:no-icon-name-prop` |

**Why AXS-5 is the primitive's job and not the app's.** The app is told to keep
an action blocked by a permission, a plan or a limit visible and inert with its
reason (`ARC-ERR-9`). It cannot
comply on its own: the control it was handed swallows pointer events and refuses
focus the moment it is disabled, so any tooltip the app attaches is unreachable
by keyboard and invisible to a screen reader. The channel has to come from
inside. A law that the consumer is structurally unable to satisfy is not a law,
it is a complaint.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.

| ID | Law | How a primitive expresses it |
|---|---|---|
| `ARC-ERR-9` | A block of permission, plan or limit is stated. | `AXS-5`: the component supplies the channel the reason travels on |
| `ARC-CTR-1` | A contract is declared once. | the name requirement lives in `.types.ts`, so every consumer inherits it |

## 🛠️ Project-specific

**Mechanisms per rule:**

- **AXS-1** — the discriminated union does the work, so the wrong call does not
  compile:

```typescript
type ButtonProps =
  | { size?: Exclude<ButtonSize, IconSize>; children: ReactNode; label?: never }
  | { size: IconSize; children?: never; label: string }
```

  An icon-only button without a `label` is a type error, not a review comment.
  This is `PROP-8` (discriminated modes) used for an accessibility outcome.

- **AXS-2** — the same boolean that drives the variant drives the attribute.
  `loading` renders the indicator, blocks interaction **and** exposes a busy
  state; `invalid` styles the field **and** marks it invalid with its message
  associated. One prop, both consequences, decided inside (`PROP-4`).

- **AXS-3** — the focus ring is a variant in `tv()` like any other style
  (`STY-2`), built from theme tokens (`STY-8`). It is never removed, and it is
  never left to the browser default plus an `outline: none` somewhere else.

- **AXS-4** — `Modal`, `Sheet`, `DropdownMenu`, `Popover` and `Tooltip` follow
  the headless primitive's part tree exactly (`CPS-L3`). Manual focus
  management on top of it — `autoFocus` races, `element.focus()` in an effect —
  fights the trap and produces the bug it was trying to fix.

- **AXS-5** — the component owns the channel; the consumer passes a reason:

```tsx
<Button disabledReason={blockedReason}>Cancel order</Button>
```

  Inside, the control goes through `DisabledReason`
  (`src/components/tooltip/tooltip.composed.tsx`): it blocks with
  `aria-disabled` and refuses activation itself, the wrapper only tracks hover
  and focus to open the tooltip, the hidden reason is wired through
  `aria-describedby`, and focus is kept if the reason appears mid-focus. The
  consumer never assembles that by hand — which is exactly why `ARC-ERR-9`
  becomes achievable in the app.

- **AXS-6** — every animated variant carries its reduced-motion counterpart next
  to it, so the two can never drift apart.

- **AXS-L1** — icons come from `@turystack/react-icons`, are hidden from
  assistive technology inside the primitive, and never carry the name
  (`PROP-11`).

- **AXS-5 (native)** — the Button's state table is the reference, applied the
  same on both platforms:

| Rule | Is |
|---|---|
| hasReason | the reason, trimmed, is non-empty |
| showsReason | hasReason and not loading |
| looksDisabled | disabled or showsReason |
| tappable | not loading, and (not disabled or showsReason) |

- **AXS-7/8/9 (web)** — the hit area is the primitive's own size token, so
  `size="icon-sm"` still keeps the minimum; type sizes come from tokens in
  `rem`, so a box that holds text has no fixed height and survives 200 % text
  zoom; contrast is measured on the computed colours after transitions end.
  The primitive guarantees these so the screen rules can hold —
  `turystack-frontend-pattern` › `RSP-4` (touch target) and
  `turystack-frontend-pattern` › `ACC-9` (text size) are the screen side.

- **AXS-8 (native)** — a still at the largest accessibility size is part of a
  component's review: open it and confirm the value, the date and the status
  are whole.

### ❌ Never do

```tsx
// ❌ [AXS-1] an icon-only mode that accepts no name
<Button size="icon-sm" leftSection={<TrashIcon />} />

// ❌ [AXS-2] a state that exists only as a class
<div className={loading ? 'opacity-50' : ''}> // nothing announces it

// ❌ [AXS-3] removing the focus ring for looks
'focus:outline-none' // with no replacement indicator

// ❌ [AXS-4] hand-rolled overlay behavior on top of the headless primitive
useEffect(() => { closeButtonRef.current?.focus() }, []) // fights the trap

// ❌ [AXS-5] a disabled control expected to host its own tooltip
<Tooltip content={reason}><Button disabled /></Tooltip> // never reachable

// ❌ [AXS-L1] the icon carrying the accessible name
<TrashIcon aria-label="Delete" /> // the name belongs to the control
```

```swift
// ❌ [AXS-5] a disabled native control: no tap reaches it, so the reason is unreachable
TuryButton(label: cancelLabel, disabled: true, onPress: cancel).help(reason)

// ❌ [AXS-5] the reason only in a hint, which the user can turn off
.accessibilityHint(reason)

// ❌ [AXS-7] a 24 pt icon target with no grown hit area
Image(systemName: "xmark").frame(width: 24, height: 24).onTapGesture(perform: close)

// ❌ [AXS-8] a fixed size and one line: the amount ends in "…" at AX5
Text(amount).font(.system(size: 15)).lineLimit(1)
```

```kotlin
// ❌ [AXS-6] animating with no check of the animator scale
val alpha by animateFloatAsState(if (visible) 1f else 0f, tween(300))

// ❌ [AXS-8] the size frozen against the font scale
Text(status, fontSize = with(LocalDensity.current) { 14.dp.toSp() }, maxLines = 1)
```

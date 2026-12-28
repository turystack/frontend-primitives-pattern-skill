# Composition — headless, compound, provider

**Rules defined here:** `CPS-1` · `CPS-2` · `CPS-3` · `CPS-4` · `CPS-5` ·
`CPS-6` · `CPS-7` · `CPS-8` · `CPS-9` · `CPS-L1` · `CPS-L2` · `CPS-L3` — the law is the
*Invariants* table below; every ❌ item cites the id it violates.

## 🌐 Generic pattern

### Concept

The primitive **styles and types**; what delivers accessibility (focus, keyboard, aria, portal, positioning) is a **headless primitive** underneath. Components with parts present themselves as **compound components** — the consumer composes the parts, state flows through internal context. The design system's global state (theme, color scheme) lives in a **single Provider** at the app root.

### Pattern

1. Interactive element → a wrap of a headless primitive with the component's variants; raw interactive HTML only when no equivalent primitive exists.
2. Component with parts (`Modal.Header`, `Tabs.Item`) → compound with dot notation; the parts share state through the component's internal context, invisible to the consumer.
3. Render polymorphism (a button that becomes a link) → `asChild`: the component projects its behavior onto the child, with no arbitrary-element prop.
4. A primitive knows no domain: zero imports of SDK, route or business entity — the domain wrapper lives in the app (see Consumption).

On the phone, the "headless primitive" is the **system's own component**: SwiftUI on iOS, Material 3 Compose on Android. A native primitive is a thin wrapper — it calls the component its contract names, maps the props onto it and themes it — so focus, VoiceOver and TalkBack, haptics, ripple and the platform's gestures come from the system for free. Where the system and the brand disagree, the system wins. The screen has one host, the Page, and the system owns back.

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| CPS-1 | An interactive element is never raw HTML — always an accessible headless primitive; native HTML only where no equivalent primitive exists (e.g.: `input type="file"`). | The view **wraps the system component** its contract names (`ios.wraps` / `android.wraps`, first symbol first) and never redraws one the system has: no top bar in a `Layout`, tab strip in a `Row`, toast in a `Box`, button as a `clickable` surface, spinner on a `Canvas`, text field from `BasicTextField`, sheet from a gesture. Drawing is allowed only where the contract declares a `nativeException { reason, failingApi }` for that platform, and only the part the reason names; an exception the contract lacks is a report, not a decision. | `grit:no-raw-interactive` |
| CPS-2 | Component with parts = compound component with dot notation; state between the parts flows through the component's internal context, never through prop drilling demanded of the consumer. | Parts are spelled as each language takes them: iOS result builders (a Layout's `tabs:` of `Tab`, an Accordion's `items:` of `Item`), Android a scope receiver in the content lambda; state between parts flows through the environment / a `CompositionLocal`, never through the consumer. | `manual` |
| CPS-3 | Render polymorphism via `asChild` — never an `as`/`component` prop that accepts an arbitrary element and leaks control of the render. | web only — a native primitive takes no element to render as; a navigating action is the contract's own prop (the Button's `url`). | `grit:no-as-prop` |
| CPS-4 | Theme, color scheme and the design system's other global preferences live in a single Provider at the root; no primitive reads global configuration from anywhere else. | `TuryProvider` is the app's single root — theme, labels, format, colour scheme and permissions; the components read them from the environment / `CompositionLocal`. A catalog never sets one; a scoped change goes through `.environment(…)` / the `Local…` provider, never a second `TuryProvider`. | `manual` |
| CPS-5 | A primitive is domain-agnostic: zero SDK/domain/route imports; it receives ready data through a generic prop. | Same: no native-molda client, `<Audience>Api` module, HTTP client or `URLSession` in native-ui or `packages/mobile-ui`; plain fields in, events out. | `biome:noRestrictedImports` |
| CPS-6 | When the platform's own behavior and the brand disagree, **the platform wins**: the component keeps the system's control, motion, typography and gestures where the system draws them, and themes only what the system's API accepts. | The system spinner, the M3 text field with its floating label, the system chips, segmented control, navigation and tab bars, ripple, the Snackbar on Android, the system fonts inside pickers and menus. What the API refuses to theme (a `DatePicker` panel's font, a `Menu` row) stays the system's and is written in the contract's `behavior`, never drawn around. | `manual` |
| CPS-7 | A screen has **one host**: bars, search, the footer over the keyboard, toasts and back belong to the page component, and no primitive lays itself over the screen to imitate one. | The Page hosts the navigation bar, `search`, `toolbar`, the `footer` over the keyboard, `bottomBar`, the snackbar host (Android) and the system back; BulkActions swaps the Page's bars, FloatingBar (web only) is sticky in the form's own flow, a toolbar Search lives in the Page, a Toast shows through its host (`TuryToastHost`, `show()` from `\.turyToast` / `LocalTuryToast`). Nothing is a `ZStack`/`Box` overlay on the screen. | `manual` |
| CPS-8 | Back is the **platform's**: a component may intercept it to confirm or step, never replace it with a control of its own. | `onBack` intercepts the system back — iOS keeps the system chevron and edge swipe, Android `BackHandler` / `PredictiveBackHandler` (`TuryBackHandler`); no drawn back button. | `manual` |
| CPS-9 | An overlay **fits, stacks and leaves cleanly**: never taller than the screen — header and footer stay, the body scrolls, and a scrollbar exists only when there is something to scroll; Escape and an outside click close the top one alone; while it closes it still shows what it showed — the content is kept until the exit animation ends, never the first step or an empty shell for a frame. | The system presentation does it (`.sheet` detents, `ModalBottomSheet`, the dialog's own scroll); the content is not cleared until the dismissal ends. | `manual` |
| CPS-L1 | Compound components via `Object.assign(Root, { Part })` — preserves tree shaking and the parts' typing. | web only | `manual` |
| CPS-L2 | Internal context in `<name>.context.ts` in the component folder; the consuming hook throws a clear error when used outside the Root. | web only | `manual` |
| CPS-L3 | The headless primitive's composition tree is followed **exactly** — each primitive has its strict structure of parts; never improvise the hierarchy. | The system API's own structure is followed exactly: `NavigationStack + .toolbar`, `TopAppBar in a Scaffold`, as the contract's `wraps` names it — never a hand-assembled equivalent. | `manual` |

## 🛠️ Project-specific

### Mechanisms

- **CPS-1** — headless primitives via `@base-ui/react`, one module per element; the wrap applies the component's `tv()` and translates the contract (PROP-7: public `onChange` → the primitive's callback):

```tsx
// switch.tsx
import { Switch as SwitchPrimitive } from '@base-ui/react/switch'

export function Switch({ checked, defaultChecked, disabled, onChange }: SwitchProps) {
  return (
    <SwitchPrimitive.Root
      checked={checked}
      className={styles()}
      defaultChecked={defaultChecked}
      disabled={disabled}
      onCheckedChange={onChange}
    >
      <SwitchPrimitive.Thumb className={thumbStyles()} />
    </SwitchPrimitive.Root>
  )
}
```

- **CPS-L3** — the primitives' trees are strict; use the exact parts:

```tsx
// Dialog: Portal > Backdrop > Popup (not "Overlay"/"Content")
<Dialog.Root open={open} onOpenChange={onChange}>
  <Dialog.Portal>
    <Dialog.Backdrop className={backdropStyles()} />
    <Dialog.Popup className={popupStyles()}>{children}</Dialog.Popup>
  </Dialog.Portal>
</Dialog.Root>

// Menu and Popover: Portal > Positioner > Popup
```

- **CPS-9** — the popup takes `max-h` from the viewport and lays out as a column whose body is `min-h-0 overflow-y-auto`; the state behind the content is reset in `onOpenChangeComplete`, not in the handler that closes. In review, open it with the longest content at 1280 × 720, over another overlay, and close it frame by frame.

- **CPS-2/L1** — compound with `Object.assign`, nested parts included:

```tsx
// modal.tsx
const Modal = Object.assign(ModalRoot, {
  Body: ModalBody,
  Footer: ModalFooter,
  Header: Object.assign(ModalHeader, {
    Description: ModalHeaderDescription,
    Title: ModalHeaderTitle,
  }),
})

export { Modal }
```

- **CPS-L2** — internal context placed in the folder (e.g.: `layout.context.ts` sharing state between `Layout.Sidebar` and `Layout.Content`):

```ts
// layout.context.ts
export function useLayoutContext() {
  const context = useContext(LayoutContext)
  if (!context) {
    throw new Error('Layout parts must be used inside <Layout>')
  }
  return context
}
```

- **CPS-3** — `asChild` in the contract; internally the component projects its behavior onto the child via the primitive's `render` (or `Slot`).

- **CPS-4** — the library's `Provider` at the app root: applies `theme` (via `data-theme`) and `defaultColorScheme`, persisting the user's preference.

- **CPS-1/6 (native)** — `node scripts/check-wraps.mjs --report` (in native-ui) lists every component whose source does not use the symbol its contract `wraps`; a component listed there is not done. The theme reaches the system component once, through the provider (`STY-8`).

- **CPS-7 (native)** — on iOS a `TuryPage` opens its own `NavigationStack` only when nothing of the kit's above opened one; a stack the app opens itself is declared with `.turyInsideNavigationStack()`, and the content of a sheet presented from it says `.turyOutsideNavigationStack()`. On Android the Page is a `Scaffold`.

### ✅ How to do it

```tsx
<Modal open={opened} onChange={setOpened}>
  <Modal.Header>
    <Modal.Header.Title>Confirm</Modal.Header.Title>
    <Modal.Header.Description>This action is permanent</Modal.Header.Description>
  </Modal.Header>
  <Modal.Body>{children}</Modal.Body>
  <Modal.Footer>
    <Button variant="outline" onClick={close}>Cancel</Button>
    <Button variant="destructive" onClick={confirm}>Delete</Button>
  </Modal.Footer>
</Modal>
```

```tsx
// a button that navigates: Button's behavior, Link's render
<Button asChild variant="link">
  <Link to="/settings">Settings</Link>
</Button>
```

### ❌ Never do

```tsx
// ❌ CPS-1 — raw interactive HTML when a primitive exists
<div role="dialog" onKeyDown={handleEscape}>...</div>

// ❌ CPS-3 — arbitrary-element prop
<Button component="a" href="/settings" />

// ❌ CPS-5 — primitive importing domain
import { useListUsers } from '@/~sdk/user/list-users'

// ❌ CPS-2 — demanding that the consumer do the internal wiring
<Modal open={opened} bodyProps={{ isOpen: opened }} />

// ❌ CPS-9 — the content reset with the close: the first step flashes while the dialog leaves
function handleClose() { setOpen(false); setStep('address') }

// ❌ CPS-L3 — improvising the primitive's hierarchy
<Dialog.Root><Dialog.Popup>{children}</Dialog.Popup></Dialog.Root>
```

```swift
// ❌ CPS-1 — a button drawn as a tappable surface instead of the system Button
RoundedRectangle(cornerRadius: theme.radius(.md)).onTapGesture(perform: onPress)

// ❌ CPS-7 — a toast laid over the screen instead of the Page's host
ZStack(alignment: .bottom) { content; if showing { ToastCard(message) } }

// ❌ CPS-8 — a back button of the component's own
.navigationBarBackButtonHidden(true)
.toolbar { ToolbarItem(placement: .topBarLeading) { Button(action: onBack) { Image(systemName: "chevron.left") } } }
```

```kotlin
// ❌ CPS-1 — a text field built from BasicTextField instead of the M3 TextField
BasicTextField(value = value, onValueChange = onChange)

// ❌ CPS-6 — a custom spinner instead of the system's
Canvas(modifier = Modifier.size(24.dp)) { drawArc(…) }

// ❌ CPS-7 — a top bar drawn in a Row instead of the Page's TopAppBar
Row(modifier = Modifier.fillMaxWidth().height(56.dp)) { Text(title) }
```

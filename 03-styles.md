# Styles — internal variants, zero className

**Rules defined here:** `STY-1` · `STY-2` · `STY-3` · `STY-4` · `STY-5` ·
`STY-6` · `STY-7` · `STY-8` · `STY-9` · `STY-10` · `STY-L1` · `STY-L2` · `STY-L3` ·
`STY-L4` · `STY-L5` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

## 🌐 Generic pattern

### Concept

The component is the **absolute owner of its look**. Every style is resolved internally by a declarative variant system: base + named variations + defaults. The public API knows only the semantic variants (`variant`, `size`) — class, color and spacing never cross the component's boundary, in either direction. When an **app** needs its own identity, that is a **theme** decision — design tokens selected once in the root Provider — never an instance decision.

### Pattern

1. One variant object per styleable element: the root element's + one per sub-element.
2. Each object declares `base` (what never changes), `variants` (each axis of variation), `defaultVariants` (the canonical one) and `compoundVariants` (intersections).
3. The variant keys mirror the contract's unions 1:1 — the type in `.types.ts` and the `tv()` tell the same story.
4. Every color/surface references the theme's **semantic tokens** (`primary`, `muted`, `destructive`...) — swapping the theme swaps the whole identity without touching a component.

On the phone the variant system is a **pure rules table** (`Tury<Name>Appearance` on iOS, `<Name>Spec` on Android) keyed by the generated enums, and the look reaches the system control through the API the system offers for it — its style protocol on iOS, the `MaterialTheme` the provider builds on Android. The theme is swappable the same way react-ui's CSS is: a product's theme values go into the root provider once, and every component reads tokens from it.

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| STY-1 | `className`/`style` never come in or go out through the component's public API — the visual resolve is 100% internal. | No look parameter in or out (`PROP-1`); the view never hands its colour, shape or font to the caller. | `grit:no-classname-prop` |
| STY-2 | Every style is declared in the variant system (base/variants/defaultVariants) — never a loose conditional class in the render (string concatenation, class ternary, inline style). | Every token, size and face the view paints is read from its `Appearance`/`Spec` rule, never a colour or size ternary in the body; a system control takes it through its style protocol (`ButtonStyle`, `TextFieldStyle`, `ToggleStyle`, `LabelStyle`) or the M3 component's own parameters, never by redrawing it. | `grit:no-conditional-class` |
| STY-3 | The contract's `variant`/`size` unions and the variant keys in the style are 1:1 — adding a value to the union without the matching variant (or vice versa) is a reprove. | The `Appearance`/`Spec` table is keyed by the generated enum's `allCases` / `entries`, so a case added to the contract fails a test until it has its rule (`TST-7`); iOS and Android apply the same table. | `gate:variant-union-parity` |
| STY-4 | Every axis of variation with a default declares `defaultVariants` — the component with no props renders the canonical one. | The defaults are the initializer's / composable's default arguments, read from the rules (`TuryInputAppearance.defaultClearable`), equal to react-ui's (`PROP-12`). | `gate:defaults-declared` |
| STY-5 | Each styleable sub-element has its own variant object; the root element's is the file's main one. | Each part the view paints has its own rule in the table (the label, the indicator, the track), named after the part. | `manual` |
| STY-6 | Intersection of axes (e.g.: `variant` ghost + `size` icon) → `compoundVariants`, never class logic in the render. | An intersection is one more rule in the table, a function of both cases, never a nested `if` in the body. | `manual` |
| STY-7 | Dimension and spacing exposed in the API follow a token scale (`sm`/`md`/`lg`, `none`/`xs`/`sm`/`md`/`lg`/`xl`) — never a numeric/arbitrary value. | Sizes and spacing come from the fixed tokens (`TurySpacing`, `TurySize`, `TuryStroke`) and the radius from the theme (`theme.radius(.md)`, `TuryTheme.radius.md`); no parameter takes a number of points or dp. | `manual` |
| STY-8 | Per-app visual identity = **theme**: a named theme of the project's `packages/theme`, named by purpose (`web` is the one a repository starts with), each app importing the one it wears after the library's stylesheet — chosen at build time, never switched at runtime. A theme writes only what it changes — design-token values (semantic CSS variables) and slot overrides — and the build completes it over react-ui's tokens, so every exported theme carries every token. The component references the token (`primary`, `muted`), never a hardcoded brand value — per-instance customization does not exist. | The theme is `TuryThemeValues` (built in code or decoded from the JSON a `native` theme of `packages/theme` builds — native-ui's CSS-to-theme conversion over the same complete CSS) handed to the root provider: iOS `.turyTheme()` / `TuryProvider` (tint, body font, the UIKit appearance proxies), Android `TuryTheme` (a `MaterialTheme` generated from it, which a wrapped M3 component reads by itself). The view reads tokens (`Color.tury.mutedForeground`, `TuryTheme.colors.primary`, `.turyType(.body)`, `TuryTheme.typography.body`); never a hex, `Color(0x…)`, `UIColor(…)`, `Color.Black`/`.White`, radius (`RoundedCornerShape(8.dp)`), face (`Font.custom`, `FontFamily.*`) or size (`.system(size:)`) literal — the Icon's SF Symbol size is the one exception. | `grit:no-hardcoded-brand` |
| STY-9 | Light and dark are resolved by the **tokens**, never by the component: no primitive branches on the color scheme, and no variant exists in a `dark` flavour. A scheme the component can see is a scheme it can get wrong in one place and right in another. | Light and dark are the theme's colour pairs: the view reads the token and the theme resolves it for the scheme in scope (iOS may pass `colorScheme` to `theme.color(_:scheme:)` to dim a resolved token, never to choose another token). No `.preferredColorScheme` to force a look, no dark variant. | `grit:no-scheme-branch` |
| STY-10 | The token set is the contract between library and app: the app chooses **values**, the library chooses **which tokens exist**. A product that needs a token react-ui does not publish declares it in its own `packages/theme`, for its own primitives — never a change proposed to react-ui, never a local variable in a screen. | native-ui's token set is its contract's (`tokens.ts`): colours, radii and the three faces are themed; spacing, sizes, strokes, motion and shadows are fixed; a native-only token says so. A product that needs one native-ui lacks declares it in `packages/mobile-ui`, for its own primitives — never a change proposed to native-ui. | `manual` |
| STY-11 | A theme's **behaviour** — a floating label, a field size, a table density — is a **component default** it declares in `themes/<name>/defaults.json`, which every app's root layout hands to `TuryProvider` (`defaults`); an explicit prop still wins. Never CSS: a selector that fakes behaviour from how components sit (`.form-field:has(> .label-root + .input-root)`, a sibling combinator between component classes) covers the controls it lists and misses the rest. The component decides how the behaviour reaches each control; the theme turns it on and paints the slots. | web only — a native theme carries tokens; a native default is the component's own default argument (`STY-4`). | `gate:theme-behaviour` |
| STY-L1 | Styles declared at the **top of the component's file** with `tv` (tailwind-variants); the root element's object is exported under the name `styles`. | web only | `gate:styles-export` |
| STY-L2 | A style shared between components lives in the owner component's `<name>.shared.ts` and is imported by the others — never copied. | web only | `manual` |
| STY-L3 | `cn()` (clsx + tailwind-merge, in `support/utils`) only for **internal** conditional merging — never to accept a class coming from outside. | web only | `grit:no-external-class-merge` |
| STY-L4 | Every element the component paints carries a stable semantic class beside its utilities, derived from the slot's key (`cellContent` → `<name>-cell-content`; a `base` or `root` → `<name>-root` or the bare `<name>`). It is the surface a theme reaches for: an element without one renders correctly and cannot be restyled. | web only | `gate:slots-named` |
| STY-L5 | Every axis the contract offers as a named choice — `variant`, `size`, `tone`, `density` — is published on the element that carries the root slot as `data-<axis>`, with its resolved value: the default when the prop was left out. `axes(styles, { variant, size })` from `support/utils` does it. Handing the axis to the component that paints the root (`<Table density={density}>`) publishes it there. When the root is another component that publishes its own axis of the same name — a `Button` trigger — the attribute goes on the first element the component paints itself, so neither value lies about the other — and a component whose own axis would land on an element that already publishes another meaning under that name (a formatter's `variant` on its Typography value) always renders its own root to carry it. The slot class reaches every instance; the attribute is what lets a theme reach one variant of it. | web only | `gate:axes-published` |

## 🛠️ Project-specific

### Mechanisms

- **STY-1..6/L1** — the `Button` pattern: root exported as `styles`, sub-element with its own tv:

```ts
// button.tsx (top of the file)
import { tv } from 'tailwind-variants'

const contentStyles = tv({
  base: 'inline-flex items-center gap-2',
  variants: {
    loading: {
      true: 'invisible',
    },
  },
})

export const styles = tv({
  base: 'relative inline-flex cursor-pointer items-center justify-center gap-2 rounded-md font-medium text-sm transition-colors disabled:pointer-events-none disabled:opacity-50',
  defaultVariants: {
    size: 'md',
    variant: 'default',
  },
  variants: {
    block: {
      true: 'w-full',
    },
    size: {
      lg: 'h-11 px-8',
      md: 'h-10 px-4 py-2',
      sm: 'h-9 px-3',
    },
    variant: {
      default: 'bg-primary text-primary-foreground hover:bg-primary/90',
      ghost: 'hover:bg-accent hover:text-accent-foreground',
      outline: 'border border-input bg-input/30 hover:bg-accent',
    },
  },
})
```

- **STY-8** — a theme is `packages/theme/themes/<name>/theme.css`: token values on `:root` and `.dark`, and slot overrides, only what it changes. `themes.json` declares each theme with its target, and the build writes it complete over react-ui's tokens and keeps the package's `exports` equal to that list:

  | `target` | Builds | The app reads it as |
  |---|---|---|
  | `web` | `dist/<name>.css` | `@import '@acme/theme/<name>'` in `styles.css`, after `@turystack/react-ui/styles.css` |
  | `native` | `dist/<name>.theme.json` (`fonts: false` leaves a face the app does not ship out) | `TuryThemeValues(json:)` · `TuryThemeValues.fromJson(…)` |

  Another theme is one file and one declaration — never a second package, never a copy of the tokens it does not change. Dark mode is the `.dark` class, which the Provider applies and persists. The component only uses the token's utility class (`bg-primary`) — never the color behind it.

- **STY-11** — a web theme's behaviour is `themes/<name>/defaults.json`, typed by react-ui's `ComponentDefaults`. The build writes `dist/<name>.defaults.json` (`{}` when the theme has none) and `dist/<name>.defaults.ts` (`satisfies ComponentDefaults`, so the app's `pnpm typecheck` refuses a misspelt component, prop or value), exported as `@acme/theme/<name>/defaults`; the root layout passes it on, and a subtree narrows it with `ComponentDefaultsProvider`:

  ```tsx
  // themes/jade/defaults.json — { "FormField": { "labelFloating": true } }
  import themeDefaults from '@acme/theme/jade/defaults'

  <TuryProvider defaults={themeDefaults}>…</TuryProvider>
  <ComponentDefaultsProvider defaults={{ Input: { size: 'sm' } }}>
    <FilterBar>…</FilterBar>
  </ComponentDefaultsProvider>
  ```

  The theme build is the gate: it fails on a `:has()` whose argument holds a sibling combinator or another component's `-root`, and on a sibling combinator between component classes, naming the selector and `defaults.json`. A component reading its own content (`.button:has(> svg)`) or a state (`.form-floating-label[data-resting]`) is look, and stays. `gate:theme-behaviour` enforces it in the runner on every `themes/<name>/theme.css`, and also fails an app's `TuryProvider` mounted without `defaults`. Look stays in tokens: `--field-height-sm|md|lg` sizes every field's box and `--field-inset-sm|md|lg` insets its text; a floating label's geometry is react-ui's, computed from those and from `--field-label-line`/`--field-value-line`, so a theme writes no label geometry (`.form-floating-label { top… }` is a patch, not look). A sm field never floats. `--surface` (set by Card, Modal, Sheet, Popover) is the colour behind what is painted now. A Button a component renders inside itself always names its `size`, so a theme's `Button` default reaches only the screen's own Buttons.

- **STY-L5** — the axes go on the element that carries the root slot, after `data-slot`:

```tsx
import { axes } from '@/support/utils'

<ButtonPrimitive
  className={classes}
  data-slot="button"
  {...axes(buttonShared, {
    size,
    variant,
  })}
/>
// → data-size="md" data-variant="default" when both were left out
```

- **STY-2/3/8 (native)** — the rules live in a pure table and the view only applies them; the theme reaches the system control through its style protocol on iOS and through `MaterialTheme` on Android, which an M3 component reads by itself (pass `colors =` / `shape =` only for a semantic tone or what the contract names):

```swift
// the primary variant wraps the system's own filled button and only themes it:
// the pure table (TuryButtonAppearance) says .borderedProminent + tint .primary
Button(action: action) { label }
  .buttonStyle(.borderedProminent)
  .buttonBorderShape(.roundedRectangle(radius: theme.radius(.md)))
  .tint(TuryColor.primary) // the theme token the system style fills with
  .controlSize(appearance.controlSize)
```

  The modifier chain above is illustrative: the real one is
  `TuryButtonSystemStyle` in the component's folder, fed by
  `TuryButtonAppearance`; read it before adding a case. A custom `ButtonStyle`
  that redraws the fill is reserved for what the system lacks (`outline`). Text over a tone's 14 % tint writes in
  the tone's strong token (`primaryStrong`, `successStrong`…), on a solid fill
  in the tone's foreground; selection borders and focus rings stay `primary`.

- **STY-8 (native theme)** — a product passes its theme once at the root, never per component:

```swift
RootView().turyTheme(try TuryThemeValues(json: themeJson))
```

```kotlin
TuryTheme(theme = TuryThemeValues.fromJson(json, fontFamilies = mapOf("Geist" to geist))) { App() }
```

- **STY-L2** — `button.shared.ts` when another component (e.g.: a menu trigger that looks like a button) needs the same look: the `tv` lives there and both import it.

- **STY-L3** — `cn()` merges the `tv()` result with internal conditional classes that are not an axis of variation; it never receives a class from a prop.

### ✅ How to do it

```ts
// new visual need = a new declared variant (union + tv, 1:1)
variant: {
  'link-muted': 'text-foreground underline underline-offset-4',
}
```

```ts
// intersection via compoundVariants
compoundVariants: [
  {
    class: 'px-0',
    size: 'sm',
    variant: 'link',
  },
]
```

### ❌ Never do

```tsx
// ❌ STY-1 — accepting a class from outside
export type ButtonProps = { className?: string }

// ❌ STY-2 — conditional class in the render
<button className={`btn ${loading ? 'opacity-50' : ''}`} />

// ❌ STY-2 — inline style
<button style={{ width: block ? '100%' : undefined }} />

// ❌ STY-7 — arbitrary value in the API
<Flex gap={13} />

// ❌ STY-L5 — the raw prop: absent when left out, so the default is unthemeable
<div className="toggle-group" data-size={size} />

// ❌ STY-8 — hardcoded brand color instead of a semantic token
variant: {
  default: 'bg-[#7c3aed] text-white',
}
```

```swift
// ❌ STY-8 — colour, radius and face literals in a native view
.background(Color(red: 0.49, green: 0.23, blue: 0.93))
.clipShape(RoundedRectangle(cornerRadius: 8))
.font(.custom("Geist", size: 15))

// ❌ STY-9 — choosing a token per scheme
.foregroundStyle(colorScheme == .dark ? Color.white : Color.tury.foreground)

// ❌ STY-2 — redrawing a system control instead of styling it
RoundedRectangle(cornerRadius: theme.radius(.md)).onTapGesture(perform: onPress)
```

```kotlin
// ❌ STY-8 — overriding what MaterialTheme already gives the M3 component
Button(onClick = onPress, colors = ButtonDefaults.buttonColors(containerColor = Color(0xFF7C3AED)), shape = RoundedCornerShape(8.dp)) { … }
```

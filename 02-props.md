# Props — the primitive's API

**Rules defined here:** `PROP-1` · `PROP-2` · `PROP-3` · `PROP-4` · `PROP-5` ·
`PROP-6` · `PROP-7` · `PROP-8` · `PROP-9` · `PROP-10` · `PROP-11` · `PROP-12` ·
`PROP-13` · `PROP-14` — the law is the *Invariants* table below; every ❌ item
cites the id it violates.

## 🌐 Generic pattern

### Concept

The prop **is** the design system's API: it dictates the component's behavior, and the component works out on its own how that turns into UI. The consumer declares **intent** (`variant="destructive"`, `loading`, `mode="multiple"`) — never appearance (class, color, padding). Every new prop is an API decision: think the way the big design systems (Mantine, Ant Design, Chakra) think — established name, enumerated value, sensible default.

### Pattern

A primitive's contract is composed of these blocks, always in this logic:

1. **Named unions** for every value domain (`ButtonVariant`, `ButtonSize`) — exported, reusable by wrappers.
2. **State booleans** (`loading`, `disabled`, `block`) — each with a well-defined compound effect (loading also disables).
3. **Sections** for adjacent content (`leftSection`, `rightSection`) — the consumer passes the node, the component resolves position and spacing.
4. **Controlled/uncontrolled pair** (`value` + `defaultValue` + `onChange`) for every component with a value.
5. **Mutually exclusive modes** as a discriminated union — the type forces the correct props for each mode.
6. **Generics** in data components — the option type flows from the consumer, with extractors for label/value.
7. **Text and numbers** — every visible word is a prop or a library label, every number, amount and date goes through the library's formatter.

The same blocks hold on the phone, with the same names and defaults as react-ui: a native primitive is the web one spelled in Swift and Kotlin, and every place it departs on purpose is written down.

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| PROP-1 | A prop is semantic and dictates behavior; **no** prop passes CSS through — there is no `className`, `style`, free-form color, numeric spacing or any arbitrary visual value in the public API. **No margin prop either: placement is the caller's.** | No colour, shape, font, padding or margin parameter and no style/tint passthrough. iOS: the caller places the view with its own modifiers after the call. Android: the one `modifier: Modifier = Modifier` (after the options, before the content lambdas) carries size and placement only — a caller who paints through it (`background`, `border`, `clip`) breaks the contract. | `grit:no-classname-prop` |
| PROP-2 | Every value domain is a **named and exported** union (`ButtonVariant = 'default' \| 'ghost' \| ...`), never an inline union on the prop. | Closed sets are the **generated enums** (`Tury<Name><Prop>`, `TuryTone`; a closed field of an object prop is `Tury<Name><Field>`), the same cases as react-ui in camelCase on both sides — never retyped, never a `String`. In `packages/mobile-ui`, a `public enum` / `enum class` named after the component and the prop. | `grit:no-inline-union` |
| PROP-3 | Before naming a new prop, check what Mantine/Ant Design/Chakra call the same concept; only invent a name with no established precedent. | The name is react-ui's (`PROP-12`); events are `on<Event>` (`onPress`, `onChange`, `onDismiss`). A concept react-ui lacks follows the same research. | `manual` |
| PROP-4 | Interactive state via booleans with a defined compound effect: `loading` shows an indicator **and** blocks interaction; `disabled` blocks; `block` takes up the full width. On a field someone types in, `loading` therefore means the **field** cannot be used yet; work that runs while they type (an availability check) shows its indicator in a section and blocks nothing. | Same booleans, same effects, decided in the `Appearance`/`Spec` state table; `loading` wins over a `disabledReason` (no bubble, the tap ignored). | `test:compound-state` |
| PROP-5 | Adjacent content comes in through sections (`leftSection`/`rightSection`); the component owns the layout between section and content. | Same names, never `startIcon`/`leading`: iOS a `@ViewBuilder` closure (`leftSection: { TuryIcon(.search) }`), Android a composable lambda (`leftSection = { TuryIcon(TuryIconName.Search) }`). | `manual` |
| PROP-6 | A component with a value exposes the pair `value` (controlled) + `defaultValue` (uncontrolled) + `onChange` — never just one of the sides. | Inputs are controlled, the platform's way: iOS a `Binding` (`value: $email`), Android `value` + `onChange` (state hoisting). The uncontrolled side is the caller's `@State` / `remember`. | `gate:controlled-pair` |
| PROP-7 | `onChange` delivers the **domain value** (string, number, `T[]`, `null`), never the platform's raw event. | Same: the `Binding` and `onChange` carry the domain value (`String?`, `[String]` / `List<String>`), never a platform event or a field's internal state. | `grit:onchange-delivers-value` |
| PROP-8 | Mutually exclusive modes = discriminated union on the `mode` prop; the type of `value`/`onChange` changes with the mode and the compiler rejects an invalid combination. | One initializer / overload per mode, the value's type following it (single `Binding<String?>` / `String?`, multiple `Binding<[String]>` / `List<String>`), `mode` a generated enum — the compiler picks, a wrong pair does not build. | `manual` |
| PROP-9 | A data component is generic (`<T, I, O>`): `options: T[]` + `optionLabel`/`optionValue` extractors as `keyof T` or a function — the consumer never pre-maps data into a component-specific shape. | native-ui's option components take its own option value (`SelectOption` with an id and a label), a departure declared as `parity` in the contract entry; a mobile-ui primitive follows the same shape so a screen maps once. | `manual` |
| PROP-10 | Every optional behavior prop has a default declared in the component (destructuring or `defaultVariants`) — a consumer who passes nothing gets the canonical primitive. | Defaults are the initializer's / composable's default arguments, read from the `Appearance`/`Spec` where they are rules (`TurySelectAppearance.defaultMode`), and equal react-ui's unless `parity` says otherwise. | `manual` |
| PROP-11 | An icon enters as a **node slot** (`leftSection`, `icon`), never as a name string the component resolves. Icons come from `@turystack/react-icons`; the primitive sizes and hides them (`AXS-L1`) and never ships an icon registry of its own. | An icon is a **semantic name**, the generated `TuryIconName` from react-icons' semantic set — iOS draws its SF Symbol, Android its Material Symbol (Outlined; filled marks selected) — passed as `TuryIcon(name)` in a section or as the `icon:` the contract names. Never a raw SF Symbol / Material Symbol string, never an image of the component's own; a product's own glyph is an SVG converted to an asset per platform. | `grit:no-icon-name-prop` |
| PROP-12 | A primitive that exists on more than one platform keeps **one API**: the same component name, prop names, closed-set cases and defaults as react-ui; every deliberate departure is written down where the contract lives, one line each, never discovered in a screen. | native-ui: the contract entry's `parity` list holds each departure (a default, a prop that does not apply on a phone); everything else is react-ui's. `packages/mobile-ui`: a piece that also exists in `packages/web-ui` keeps that piece's names and defaults. | `manual` |
| PROP-13 | Text the component draws or speaks is a **prop** or one of the library's **component messages**; no string literal is drawn or announced by the component, and a text with a number is a function of the component messages, never concatenation. | Messages come from `@turystack/native-i18n` (generated from react-i18n's component messages): iOS `@Environment(\.turyMessages)`, Android `TuryTheme.messages`; error codes through `TuryErrorText`. Never a component table of its own (`.xcstrings`, `strings.xml`), never a system word (`android.R.string.ok`, a UIKit bundle string). A missing key waits in `pendingMessages`; it is never inlined. | `manual` |
| PROP-14 | Numbers, amounts, percents, dates and times are formatted through the **library's formatter**, configured once at the root (locale, currency, time zone, patterns) — never by an ad-hoc call to the device's or browser's locale in the component. | `TuryFormat` (iOS `@Environment(\.turyFormat)`, Android `TuryTheme.format`), set on `TuryProvider`; never `Locale.current` / `Locale.getDefault()`, the device's time zone or a hand-built `DateFormatter` / `SimpleDateFormat`. | `manual` |

## 🛠️ Project-specific

### Mechanisms

- **PROP-1/2/4/5** — canonical `Button` contract (no `className`, no `style`; `ariaLabel` gives the icon-only button an accessible name):

```ts
// button.types.ts
export type ButtonType = 'button' | 'submit' | 'reset'

export type ButtonSize = 'sm' | 'md' | 'lg' | 'icon-sm' | 'icon-md' | 'icon-lg'

export type ButtonVariant =
  | 'default'
  | 'destructive'
  | 'outline'
  | 'dashed'
  | 'secondary'
  | 'ghost'
  | 'link'

export type ButtonProps = {
  ariaLabel?: string
  form?: string
  type?: ButtonType
  size?: ButtonSize
  variant?: ButtonVariant
  leftSection?: React.ReactNode
  rightSection?: React.ReactNode
  block?: boolean
  loading?: boolean
  disabled?: boolean
  asChild?: boolean
  onClick?: React.MouseEventHandler<HTMLButtonElement>
}
```

- **PROP-6/7/8/9** — `Select` with modes and generics; `K extends SelectMode` selects the contract:

```ts
// select.types.ts
export type SelectMode = 'single' | 'multiple'

export type BaseSelectProps<T, O> = {
  options: T[]
  optionLabel: keyof T | ((option: T) => string)
  optionValue: keyof T | ((option: T) => O)
  renderOption?: (option: T) => React.ReactNode
  placeholder?: string
  searchable?: boolean
  clearable?: boolean
  disabled?: boolean
  loading?: boolean
  size?: SelectSize
}

export type SelectSingleProps<T, I = string, O = I> = BaseSelectProps<T, O> & {
  mode: 'single'
  value?: I | null
  defaultValue?: I | null
  onChange?: (value: O | null) => void
}

export type SelectMultipleProps<T, I = string, O = I> = BaseSelectProps<T, O> & {
  mode: 'multiple'
  value?: I[]
  defaultValue?: I[]
  onChange?: (value: O[]) => void
}

export type SelectProps<
  T,
  I = string,
  O = I,
  K extends SelectMode = SelectMode,
> = K extends 'single'
  ? SelectSingleProps<T, I, O>
  : K extends 'multiple'
    ? SelectMultipleProps<T, I, O>
    : never
```

- **PROP-10** — visual defaults live in the `tv()`'s `defaultVariants` (see Styles); behavior defaults in the destructuring:

```tsx
function Button({ type = 'button', ...props }: ButtonProps) {}
```

- **PROP-1/5/6/11 (native)** — the conventions as each language spells them:

```swift
TuryButton(
  label: sendLabel,
  variant: .primary,
  loading: sending,
  leftSection: { TuryIcon(.email) },
  rightSection: { EmptyView() },
  onPress: send
)
.padding(.top, TurySpacing.md)
```

```kotlin
TuryButton(
  label = sendLabel,
  onPress = send,
  variant = TuryButtonVariant.Primary,
  leftSection = { TuryIcon(TuryIconName.Email) },
  loading = sending,
  modifier = Modifier.padding(top = TurySpacing.Md),
)
```

### ✅ How to do it

```tsx
// intent, not appearance
<Button variant="destructive" size="sm" loading leftSection={<Trash2 />}>
  Delete
</Button>

// onChange delivers the value
<Select
  mode="multiple"
  options={users}
  optionLabel="name"
  optionValue="id"
  value={selected}
  onChange={setSelected}
/>
```

### ❌ Never do

```tsx
// ❌ PROP-1 — CSS passthrough in the public API
<Button className="bg-red-500" style={{ padding: 8 }} />

// ❌ PROP-2 — inline union, no exported name
type Props = { variant?: 'default' | 'ghost' }

// ❌ PROP-7 — onChange leaking the DOM event
onChange?: (event: React.ChangeEvent<HTMLInputElement>) => void

// ❌ PROP-8 — mode as a loose boolean instead of a discriminated union
type Props = { multiple?: boolean; value?: string | string[] }

// ❌ PROP-9 — forcing the consumer to pre-map the data
options: Array<{ label: string; value: string }>
```

```swift
// ❌ PROP-1 — a look parameter on a native primitive
TuryButton(label: "Pay", tint: .red, cornerRadius: 12, onPress: pay)

// ❌ PROP-2 — retyping a generated enum
enum ButtonVariant: String { case primary, ghost }

// ❌ PROP-11 — a raw SF Symbol name instead of TuryIconName
TuryIconButton(icon: "trash.fill", label: deleteLabel, onPress: remove)

// ❌ PROP-13 — a literal drawn by the component
Text("Cancelar")

// ❌ PROP-14 — the device's locale instead of TuryFormat
Text(amount.formatted(.currency(code: Locale.current.currency?.identifier ?? "BRL")))
```

```kotlin
// ❌ PROP-1 — painting through the placement modifier
TuryCard(modifier = Modifier.background(Color(0xFF7C3AED)).clip(RoundedCornerShape(12.dp)))

// ❌ PROP-5 — side content under another name
TuryInput(label = label, value = value, onChange = onChange, startIcon = { … })
```

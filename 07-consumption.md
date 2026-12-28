# Consumption — using and extending primitives

**Rules defined here:** `USO-1` · `USO-2` · `USO-3` · `USO-4` · `USO-5` ·
`USO-6` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

## 🌐 Generic pattern

### Concept

The consumer of a primitive works **against the real contract**, never against memory. Before using it: read the barrel (what exists) and the `.types.ts` (what each prop promises). When a capability is missing, react-ui (or native-ui, on the phone) is not where it gets built: a product only consumes it. The path is to **solve the screen with what the library has** and tell the person what is missing, with a recommendation. A **project primitive** — in `src/ui/`, `packages/web-ui` or `packages/mobile-ui` — is built when they ask for one, and consumed afterwards; a visual workaround in a screen does not exist, because there is no `className` to work around with. A domain wrapper derives its contract from the primitive.

### Pattern

1. **Discovery before anything else**: barrel → `.types.ts` → showcase page → implementation, in that order, until the doubt dies.
2. **Domain wrapper** (e.g.: a user select): derives its props from the primitive's exported type with `Omit` of the props it manages; passes the rest through intact.
3. **Missing capability**: solve it with the react-ui components, props and variants that exist → tell the person what is missing, with a recommendation → when they ask, a project primitive (`src/ui/` for one app, `packages/web-ui` for several) → its typecheck/lint/build → consume it. Never change react-ui, never propose a change to it, never recreate the look in a screen.
4. **Project primitive**: `src/ui/<name>/` or `packages/web-ui/src/ui/<name>/` with the same 4 files, the same law for props and styles.
5. **Native**: the same path with native-ui as the base — read the contract entry and the generated initializer, solve it with what native-ui has, and tell the person what is missing; a primitive in `packages/mobile-ui` (iOS `ios/MobileUI/`, Android `android/mobileui/`) only when they ask, never a change to native-ui and never a control drawn in a screen.

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| USO-1 | Before using or extending: read the barrel and the real `.types.ts` — never invent a prop/value from memory; a prop that does not exist in the contract is a review reprove. | Read the contract entry (`src/contract/components/<group>.ts`: props, defaults, `parity`, `ios`/`android`) and the generated initializer / composable signature — never a parameter from memory. | `manual` |
| USO-2 | A domain wrapper derives its contract from the primitive (`Omit` of the managed props) — never retypes a parallel contract by hand. | A wrapper takes the primitive's own types — the generated enums, its option and value types — and forwards the parameters it does not manage unchanged; it never retypes an enum or a parallel parameter list. | `gate:no-parallel-contract` |
| USO-3 | Missing capability → solve it with what `@turystack/react-ui` / `@turystack/native-ui` has, and tell the person what is missing, with a recommendation. A project primitive (`src/ui/` for one web app, `packages/web-ui` for several, `packages/mobile-ui` on native) is built only when they ask. A product never changes either library nor proposes a change to it, and never rebuilds in a screen what a primitive should offer. | Destination `packages/mobile-ui`: a SwiftPM package under `ios/MobileUI/` and a Gradle module under `android/mobileui/`, over native-ui. It is an empty tree until the project's first native app exists. Never a `nativeException` asked of native-ui for a product's need, never a control drawn in a screen. | `manual` |
| USO-4 | A project primitive lives in the app's `src/ui/` or in `packages/web-ui` (web) or `packages/mobile-ui` (native) and follows this skill **in full** (no showcase page and no catalog, see STB-4 — semantic props, internal variants, no `className` or look parameter). | Same law in full: wraps the system component, theme tokens only, labels and `TuryFormat`, rules in an `Appearance`/`Spec` with its test, a semantics test, `testId`, `disabledReason`. | `manual` |
| USO-5 | Never duplicate an existing primitive — neither by copying the folder, nor by recreating it with raw HTML; a UI concept has exactly one owner. | Never a copy of a `Tury<Name>` into `packages/mobile-ui` to change it, never the same control rebuilt from SwiftUI / Compose building blocks. | `gate:no-duplicate-primitive` |
| USO-6 | Changed a primitive → update contract, tests, barrel and — in react-ui — the showcase page's examples and props table together, and validate the package (typecheck · lint · build) before consuming the change. | Update the initializer, `Appearance`/`Spec`, both tests — and in native-ui the contract entry, the generated files and the catalog — together; build and test the package on both platforms before an app consumes it. | `manual` |

## 🛠️ Project-specific

### Mechanisms

- **USO-1** — discovery in seconds:

```sh
rg "export" src/index.ts                             # what the library exports
rg --files src/components | rg 'types.ts$'           # every contract
rg -n "loading|variant|size|mode|onChange" src/components -g '*.types.ts'
```

- **USO-2** — domain wrapper deriving from `SelectProps`:

```tsx
// components/users/user-select.tsx (in the app, next to the domain)
import { Select, type SelectProps } from '@turystack/react-ui'

type UserSelectProps<K extends 'single' | 'multiple'> = Omit<
  SelectProps<User, string, string, K>,
  'loading' | 'onSearchChange' | 'optionLabel' | 'optionValue' | 'options' | 'searchable'
>

export function UserSelect<K extends 'single' | 'multiple'>(
  props: UserSelectProps<K>,
) {
  const [search, setSearch] = useState('')
  const users = useListUsers({ search })

  return (
    <Select
      {...props}
      loading={users.isLoading}
      onSearchChange={setSearch}
      optionLabel="name"
      optionValue="id"
      options={users.data ?? []}
      searchable
    />
  )
}
```

- **USO-4** — product primitive in `src/ui/`, same grammar:

```
src/ui/kanban-column/
├── kanban-column.tsx
├── kanban-column.types.ts
└── kanban-column.test.tsx
```

- **USO-6** — validating the project primitive's package before consuming:

```sh
pnpm typecheck && pnpm check && pnpm build
```

### ✅ How to do it

- A native app needs a control native-ui lacks? Check the contract's components and a composition of them first; if none fits, solve the screen without it and tell the person. When they ask for it, it is a `packages/mobile-ui` primitive, written on both platforms with this skill.
- `Button` missing `variant="link-muted"`? First check a variant react-ui already has. If none fits, use the closest one and tell the person. When they ask for it, it is a project primitive — e.g. `MutedLink` in `src/ui/` (or `packages/web-ui` when several apps need it), with its own `.types.ts`, `tv()` and test, composing react-ui where it can — and only then use it. Never a change to react-ui.
- The wrapper keeps the base props (`value`, `onChange`, `placeholder`, `disabled`, `size`, `clearable`) inherited from the primitive — the wrapper's consumer loses no API.

### ❌ Never do

```tsx
// ❌ USO-3 — rebuilding in the app what the primitive should offer
<div className="rounded-md border px-3">
  <input className="outline-none" />
</div>

// ❌ USO-2 — parallel contract typed by hand
type UserSelectProps = {
  value?: string
  onChange?: (value: string) => void
  placeholder?: string
}

// ❌ USO-5 — local copy of an existing primitive
src/ui/button/button.tsx

// ❌ USO-3 — a primitive nobody asked for, because react-ui has no board of columns
src/ui/kanban-column/kanban-column.tsx

// ❌ USO-1 — prop invented from memory
<Button color="red" fullWidth />
```

```swift
// ❌ USO-3 — a control drawn in a screen instead of a mobile-ui primitive
HStack { Image(systemName: "star.fill"); Text(rating) }.padding(8).background(Color.yellow)

// ❌ USO-5 — native-ui's Button copied into the product to change it
packages/mobile-ui/ios/MobileUI/Sources/MobileUI/…/TuryButton.swift
```

# Component Structure

**Rules defined here:** `CMP-1` · `CMP-2` · `CMP-3` · `CMP-4` · `CMP-5` ·
`CMP-6` · `CMP-7` · `CMP-L1` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

## 🌐 Generic pattern

### Concept

A primitive is **self-contained**: contract, style, behavior, living doc and test live together, in a single folder named after the component. Whoever looks at the folder sees the whole component; whoever looks at the barrel sees the whole public API.

### Pattern

```
<name>/
├── <name>.tsx           # implementation (imports the contract)
├── <name>.types.ts      # contract: props and named unions
├── <name>.test.tsx      # tested contract: observable behavior
└── index.ts             # in a package only — barrel: re-exports component + types
```

An app-local primitive (`apps/<app>/src/ui/<name>/`) is the first three files: an app has no index, and a screen imports `@/ui/<name>/<name>` (`turystack-frontend-pattern` › `STR-2`, `STR-3`).

Auxiliary files go into the same folder whenever they exist: styles and internal composition types shared between components (`.shared.ts`, with its `.composed.ts` — see `CMP-6`), pure utilities (`.utils.ts` + `.utils.test.ts`), static data (`.data.ts`), internal context (`.context.ts`).

Native keeps the same shape, spelled by each build system: one folder (iOS) or
package (Android) per component holding the view and its pure rules, with the
tests in the platform's test targets:

```
ios/…/Components/<Name>/
├── Tury<Name>.swift              # the view: wraps the system component
└── Tury<Name>Appearance.swift    # pure rules: tokens, sizes, state table
ios/Tests/…/Tury<Name>Tests.swift # Swift Testing, keyed by the generated enums

android/…/<package>/
├── Tury<Name>.kt                 # the composable: wraps the Material 3 component
└── <Name>Spec.kt                 # the same pure rules
android/…/src/test/…/<package>/<Name>SpecTest.kt
android/…/src/androidTest/…/<package>/Tury<Name>SemanticsTest.kt
```

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| CMP-1 | One component = one folder with implementation, contract (`types`) and test, and in a package its barrel; in `@turystack/react-ui` (Turystack repository only), its living doc is the showcase page, never a file in the folder (`STB-L1`). None is optional in its context. | One folder (iOS) / package (Android) with the view and its `Appearance`/`Spec`, plus a unit test and a semantics test per platform; in native-ui, a catalog in each example app too. Nothing is optional on either platform. | `gate:component-files` |
| CMP-2 | In a package, the component barrel re-exports the component **and** every public type, and the consumer imports only from the package's root barrel — never a deep import of an internal file. An app-local primitive has no barrel: its app imports the component's file or its `.types` (`turystack-frontend-pattern` › `STR-3`). | No barrel files: the surface is what is `public`; helpers stay `internal`/`private`, and the consumer imports the module (`NativeUI`, `com.turystack.nativeui`), never a file. | `gate:barrel-shape` · `gate:contract-sync` |
| CMP-3 | An auxiliary file (shared style, pure util, data, context) lives in the component folder and is prefixed with its name; a pure util carries its own test. | Same: `Tury<Name>Appearance.swift` / `<Name>Spec.kt` sit beside the view and carry their own unit test. | `gate:component-files` |
| CMP-4 | Folder and files in kebab-case with the component's name; the exported name is the PascalCase equivalent (`date-range-input/` → `DateRangeInput`). | The type and its file share one PascalCase name (`TuryPasswordInput.swift`, `TuryPasswordInput.kt`); an Android package is the name in lower case, whole (`passwordinput`). native-ui prefixes every component `Tury` so it never shadows SwiftUI or Material. | `gate:kebab-case` |
| CMP-5 | The contract lives in its own file, separate from the implementation — the implementation **imports** the contract, never defines it inline. | native-ui: the contract entry (`src/contract/components/<group>.ts`) generates the closed sets; the view only obeys it. `packages/mobile-ui`: the initializer / composable parameters are the contract, and the pure rules live in `Appearance`/`Spec`, never in the view's body. | `gate:component-files` |
| CMP-6 | A barrel (component `index.ts` or the root one) never re-exports an internal module — nothing whose path ends in `.shared` or `.composed`; internal composition stays reachable only inside the package. | Composition-only API stays `internal`; what only a catalog or a capture may set sits behind `@_spi(Capture)` (iOS) / `@OptIn(TuryCaptureApi::class)` (Android), never `public` to a product. | `gate:barrel-internals` |
| CMP-7 | A primitive is reusable, so its exported component carries a doc comment that gives the usage context — what it is for, when to reach for it instead of a sibling, what it expects; never a comment that narrates the code, and never a law id in the file. | Same: `///` (Swift) · KDoc (Kotlin) on the public view; no law id in Swift or Kotlin. | `gate:no-law-id-in-code` · `manual` |
| CMP-L1 | Named export always; no default export in `src/` — not `export default` in any form or line count, not `export { x as default }`, not `export =`, not in the component, the barrel or the stories. Spared only where a tool reads a default: the stories' `meta`, the message dictionaries in `src/i18n/` (`turystack-frontend-pattern` › `TXT-1`), and a tool's `<name>.config.<ext>` file. The transport is not an app file: it is `@turystack/react-query-sdk/runtime`, configured from `main.tsx` with `configureClient`, a named export (`turystack-frontend-pattern` › `API-9`). | web only | `grit:no-default-export` |

## 🛠️ Project-specific

### Mechanisms

- **CMP-1/CMP-4** — folder at `src/ui/<name>/` (app) or `packages/web-ui/src/ui/<name>/` (project web UI package), all kebab-case; react-ui's own `src/components/<name>/` holds the same set — its examples live in the showcase (`STB-L1`):

```
src/components/button/
├── button.tsx
├── button.types.ts
├── button.test.tsx
└── index.ts
```

- **CMP-L1** — `no-default-export.grit` matches Biome's export nodes, not text, so a default export is caught whatever its shape or line count: `export default` before an expression, object, `function`, `async function`, `class` or `interface`; a specifier exported as `default`, bare or quoted (`export { x as default }`, `export { x as "default" }`, `export { default } from '…'`); `export * as default from '…'`; and TypeScript's `export = x`. It judges a file only when its absolute path has a `src` directory segment: in an ordinary checkout `scripts/` and the app root are outside it, but in one under `~/src/` every file is judged. Inside, three exceptions are spared, each a tool reading a default and nothing else qualifies: a story file's (`*.stories.ts`/`.tsx`) `meta`, which Storybook reads — dormant, since Turystack writes no stories and the showcase is the living doc (`STB-L1`); the message dictionaries under `src/i18n/`, which the message loader imports as `.default`; a tool config named `<name>.config.<ext>` (`vite.config.ts`, `vitest.config.ts`, `react-query-sdk.config.ts`), spared by name so the `~/src/` checkout keeps it — `.config.` in the middle of a name (`orders.config.service.ts`) is not spared. Nothing is spared for the transport: it is `@turystack/react-query-sdk/runtime`, configured from `main.tsx` with `configureClient`, a named export, and an app has no `src/api/` (`API-9`) — a `src/api/http-client.ts` with a default export fails like any other file. The fixture pair in `@turystack/frontend-config` proves each form and each exception.

- **CMP-2** — in a package, a component barrel with a double re-export; the root barrel aggregates:

```ts
// button/index.ts
export * from './button'
export * from './button.types'
```

```ts
// packages/web-ui/src/ui/index.ts (project web UI package)
export * from './components/button'
export * from './components/card'
```

- **CMP-3** — examples: `button.shared.ts` (look shared with other triggers), `phone-input.utils.ts` + `phone-input.utils.test.ts` (pure util with its own test), `layout.context.ts` (internal compound context).

- **CMP-6** — how the library composes its own primitives without widening their public contract. When a sibling needs to hand a primitive something the consumer must never pass (a slot class, the native `type` a PasswordInput toggles), two internal files carry it:
  - `<name>.shared.ts` — what siblings share: the `tv()` style and the **non-exported** composition type (`InputComposition = { rootClass?, fieldClass?, type? }`).
  - `<name>.composed.ts` — the same component re-typed to accept it: `export const ComposedInput = Input as ForwardRefExoticComponent<InputProps & InputComposition & …>`. Siblings import `ComposedInput` by relative path; the consumer only ever sees `Input` with `InputProps`.

  Neither file is named by any barrel — one `export * from './input.composed'` in `src/index.ts` hands every consumer back the `className`-shaped escape hatch `PROP-1` removed, and `gate:barrel-internals` fails on it.

- **CMP-1/3/5 (native)** — native-ui's file set per component, the Button the reference:

| | iOS (`ios/`) | Android (`android/`) |
|---|---|---|
| View | `Sources/NativeUI/Components/<Name>/Tury<Name>.swift` | `nativeui/src/main/kotlin/com/turystack/nativeui/<package>/Tury<Name>.kt` |
| Pure rules | `…/<Name>/Tury<Name>Appearance.swift` (internal struct) | `…/<package>/<Name>Spec.kt` (internal object) |
| Unit tests | `Tests/NativeUITests/Tury<Name>Tests.swift` | `nativeui/src/test/kotlin/…/<package>/<Name>SpecTest.kt` |
| Semantics | `Example/NativeUIExampleUITests/Tury<Name>UITests.swift` when it needs a real tap | `nativeui/src/androidTest/kotlin/…/<package>/Tury<Name>SemanticsTest.kt` |
| Catalog | `Example/NativeUIExample/Catalog/<Name>Catalog.swift` | `example/src/main/kotlin/…/catalog/<Name>Catalog.kt` |

  A `packages/mobile-ui` primitive keeps the first four rows inside
  `ios/MobileUI/` (SwiftPM: `Sources/MobileUI/…`, `Tests/MobileUITests/…`) and
  `android/mobileui/` (Gradle: `src/main`, `src/test`, `src/androidTest`); it
  has no catalog.

- **CMP-5** — the implementation opens by importing the contract:

```ts
// button.tsx
import type { ButtonProps } from './button.types'
```

### ✅ How to do it

```ts
// date-range-input/index.ts — barrel exports component + types, named
export * from './date-range-input'
export * from './date-range-input.types'
```

```tsx
// the consumer imports from the root barrel
import { Button, type ButtonProps } from '@turystack/react-ui'
```

### ❌ Never do

```tsx
// ❌ CMP-2 — deep import of an internal file
import { Button } from '@turystack/react-ui/dist/components/button/button'

// ❌ CMP-5 — inline contract in the implementation
export function Button(props: { variant?: 'default' | 'ghost' }) {}

// ❌ CMP-L1 — default export
export default Button

// ❌ CMP-6 — a barrel publishing internal composition
export * from './components/input/input.composed'
export type { InputComposition } from './components/input/input.shared'

// ❌ CMP-1 — component without a test — "I'll add it later" does not exist

// ❌ CMP-7 — a doc comment that cites the law or narrates the body, instead of saying how to use it
/** STY-3: maps variant to classes, then renders a span. */
export function StatusPill({ tone }: StatusPillProps) {}
```

```swift
// ❌ CMP-5 — the state table inline in the view's body instead of TuryBadgeAppearance
var body: some View {
  Text(label).foregroundStyle(tone == .success ? Color.tury.successStrong : Color.tury.foreground)
}

// ❌ CMP-6 — a capture switch public to every product
public func turyPresentsOptions() -> some View
```

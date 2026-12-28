# UI Primitive Standards

> **Purpose.** Generic pattern for writing **UI primitive components**: the grammar of how each primitive is built — prop contract, styling by variants, composition, living doc and test. **Each section splits into two parts:**
> - **🌐 Generic pattern** — the **portable law**: Concept + Pattern + an **Invariants** table indexing each rule by a stable id `XXX-n`. Holds in any UI stack (React, Vue, etc.); the text stays true after swapping frameworks.
> - **🛠️ Project-specific** — the **code** that implements each rule in the current stack: Mechanisms per rule + ✅ How to do it + ❌ Never do. Swapping stacks rewrites **only** this part.
>
> Reviews bind by **id** (`XXX-n`), never by file/line: they read the invariant in the 🌐 part and the detector/example in the 🛠️ part.
>
> **Markers:**
> - `XXX-n` **constitutional** — portable invariant (holds in any stack). `XXX-Ln` **stack lint** — exists only because of the current language/lib ergonomics and inverts in another stack; still id-registered and enforced.
>
> **Reference stack (🛠️ part):** web — TypeScript · React 19 · headless primitives (`@base-ui/react`) · tailwind-variants (`tv`) · Tailwind CSS v4 · the showcase as the living doc (no Storybook) · Vitest + Testing Library · Biome via `@turystack/frontend-config`. Style: 2 spaces · single quotes · no semicolons. Native — Swift · SwiftUI · Swift Testing · XCUITest (iOS); Kotlin · Jetpack Compose Material 3 · JUnit · Compose UI tests (Android); `@turystack/native-ui` and `@turystack/native-i18n`.
>
> **Native column.** Every Invariants table carries a *Native (iOS · Android)* cell: the same law spelled in a SwiftUI view and a Compose function, or `web only` where the law exists because of the web stack.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated there. **Never copy a comment into the code**: the one comment a primitive carries is the doc comment on its export, giving its usage context, and no law id ever (`CMP-7`).

**Rules defined here:** none — every rule this file states is defined
elsewhere and cited by id.

## Context (check BEFORE writing any component)

In a product, `@turystack/react-ui` and `@turystack/native-ui` are
**read-only**: the bases every product consumes, maintained only in the
Turystack repository. A product never changes them and never proposes a change
to them, and never completes them on its own: a project primitive exists because
the person asked for it (`USO-3`). It lives in one of four places, and **the grammar is identical in all of them** (native spells it
natively):

| | App-local (`apps/<app>/src/ui/`) | Project web UI package (`packages/web-ui`, `@repo/web-ui`) | `@turystack/native-ui` (Turystack repository only) | Project native UI package (`packages/mobile-ui`) |
|---|---|---|---|---|
| When | the person asked for it, and one web app needs it | the person asked for it, and two or more web apps of the project need it | a component every product's phone app needs, built from a contract entry | the person asked for a piece native-ui lacks, for a native app of the project |
| Structure | `src/ui/<name>/` | `packages/web-ui/src/ui/<name>/` | iOS `ios/Sources/NativeUI/Components/<Name>/` · Android `android/nativeui/src/main/kotlin/com/turystack/nativeui/<package>/` | iOS SwiftPM package `ios/MobileUI/` (`Sources/MobileUI/`) · Android Gradle module `android/mobileui/` (`com.<project>.mobileui`), one folder per primitive |
| Files | 3 — `.tsx` · `.types.ts` · `.test.tsx` | the same 3 and `index.ts` | `Tury<Name>.swift` · `Tury<Name>Appearance.swift` · `Tury<Name>Tests.swift` (+ a UI test when it needs a real tap) · `Tury<Name>.kt` · `<Name>Spec.kt` · `<Name>SpecTest.kt` · `Tury<Name>SemanticsTest.kt` · a catalog in each example app | the same set without the catalog: view · `Appearance`/`Spec` · unit test · semantics test, on each platform |
| Contract | `.types.ts` | `.types.ts` | the entry in `src/contract/components/<group>.ts`; closed sets generated as `Tury<Name><Prop>` enums | the view's initializer (Swift) · the composable's parameters (Kotlin) |
| Living doc | `.types.ts` + real usage in the routes | `.types.ts` + real usage in the apps | the catalog, a still per variant and declared capture on each platform, and a demo per platform | the initializer + real usage in the native apps |
| Exports | none — the app imports `@/ui/<name>/<name>` | the package's root barrel | what is `public`; internals stay `internal`; no barrel files | the same |
| Before creating | confirm react-ui, `packages/web-ui` **and** `src/ui/` do not cover it | confirm react-ui and `packages/web-ui` do not cover it | the contract entry exists and names what it wraps | confirm native-ui and `packages/mobile-ui` do not cover it |

**Order of preference:** an existing react-ui / native-ui component, prop or
variant, or a composition of them, telling the person what is missing → when they
ask, a project primitive in `src/ui/` (one web app), `packages/web-ui` (several
web apps) or `packages/mobile-ui` (native) → **duplicating, never** — and **changing react-ui or native-ui, never**.

`packages/mobile-ui` is born as an empty tree — folders held by a `.gitkeep`,
no `Package.swift`, no Gradle module — until the project's first native app
exists; the manifest arrives with the first piece it shares. A native
primitive built before that has no home: build the app first.

`packages/web-ui` also holds the pieces of the user's account the project's apps
render the same way (`UserNameSetting`, `UserSessionList`…), taking data by props
and emitting events, never fetching — those are feature pieces and follow
`turystack-frontend-pattern`; a primitive in the same package follows this
skill. The theme is not a primitive: it lives in `packages/theme`.

react-ui's own components are written with this same grammar, plus a
showcase page each, with an example per contract variation (the showcase is
the storybook; there is no `.stories.tsx`) — and native-ui's with the same grammar plus a catalog in
both example apps — but only inside the Turystack repository, never as part
of a product task.

## Mental model

**Build flow** (the contract comes first; the implementation obeys the contract):

```mermaid
flowchart LR
  Types[".types.ts<br/>contract"] --> Styles["tv()<br/>variants"] --> Component[".tsx"] --> Docs[".test.tsx"] --> Barrel["index.ts"] --> Showcase["showcase page<br/>example per variation"]
```

Native runs the same order: the contract entry (or, in `packages/mobile-ui`,
the initializer) → the pure `Appearance`/`Spec` table keyed by the generated
enums → the view that wraps the system component → tests and, in native-ui,
the catalog → the `public` surface.

```mermaid
flowchart LR
  Contract["contract entry<br/>generated enums"] --> Rules["Appearance / Spec<br/>pure rules"] --> View["Tury&lt;Name&gt;<br/>wraps the system"] --> Docs["tests<br/>+ catalog"] --> Public["public API"]
```

**Recurring decisions (always question them):**

- Need a different **look** → a new `variant`/`size` in the component's `tv()` — never a class coming from outside.
- Need a different **behavior** → a semantic prop; research what Mantine/Ant Design/Chakra call the same concept before inventing a name.
- The **app** wants to customize → theme (design tokens selected in the root Provider), decided once — never per instance.
- Several elements with **shared state** → compound component with internal context.
- Native wants a look the **system** does not give → the system wins; theme it where its API takes a theme, and draw only what the contract declares as a `nativeException`.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated in
this skill. They are what a primitive inherits from the architecture:

| ID | Law | How a primitive expresses it |
|---|---|---|
| `ARC-CTR-1` | A contract is declared once; downstream types derive from it. | `.types.ts` is the contract; a consumer derives with `Omit`/`Pick`, never a parallel type |
| `ARC-LAY-5` | A module is reached by its public surface. | in a package, `index.ts` exports component + types and nobody imports the internal file; in an app, the component's own file |
| `ARC-LAY-6` | Organization by unit, no folder of technical type. | one folder per component; no global `styles/` or `helpers/` |
| `ARC-ERR-9` | A block of permission, plan or limit is stated; what the record's state rules out leaves. | a control given a `disabledReason` renders inert with that reason reachable and never removes itself; whether the action is offered is the app's decision |
| `ARC-SEC-10` | Untrusted data is neutralized at the output point. | rich HTML only through a sanitizer, never a raw injection prop |

## Invariants (the most broken ones)

1. **`className`/`style` are never public props** — the whole visual resolve is internal, via `tv()`; app customization is a theme decision (tokens in the Provider), never an instance one.
2. **A prop dictates behavior** — semantic API (`variant`, `size`, `loading`, `block`), never a CSS passthrough.
3. **Every component = the complete file set for its context**: `.tsx` · `.types.ts` · `.test.tsx`, and `index.ts` in a package — and, in react-ui itself (Turystack repository only), a showcase page with an example per contract variation (`STB-1`) (the barrel exports component + types; named export, never default).
4. **Strongly typed contract**: every value domain is a named, exported union; controlled/uncontrolled as the `value`/`defaultValue`/`onChange` pair; `onChange` delivers the value, never the DOM event.
5. **An interactive element is never raw HTML** — always an accessible headless primitive.
6. **Before inventing a prop, read the real `.types.ts`** (native: the contract entry and the generated initializer); capability missing → solve it with what react-ui or native-ui has and tell the person; a project primitive (`src/ui/`, `packages/web-ui` or `packages/mobile-ui`) only when they ask; never change either library, never work around it in a screen.
7. **A native primitive wraps the system component** it is named after — it never redraws a control the system has, and the system wins when it and the brand disagree.
8. **Names, props and defaults are at parity with react-ui** on every platform; side content is `leftSection`/`rightSection`; closed sets are the generated enums, never retyped; a blocked control carries `disabledReason` and reads `Protected`.
9. **Every colour, radius and face comes from the theme** — no hex, radius, font or size literal on any platform; light and dark come from the theme's values.

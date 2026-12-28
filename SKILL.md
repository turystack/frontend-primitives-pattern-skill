---
name: turystack-frontend-primitives-pattern
description: "The unit grammar for Turystack UI primitives — how ONE primitive component is written, on the web and on the phone. Web: in a product's own code, app-local (src/ui/) or the project's web UI package (packages/web-ui), over @turystack/react-ui. Native: inside @turystack/native-ui itself (a wrapper of SwiftUI and Material 3 Compose, Turystack repository only) or in a product's packages/mobile-ui (SwiftPM under ios/MobileUI/, Gradle under android/mobileui/). react-ui and native-ui are the bases every product consumes and never changes: a product composes their components, props and variants, and a project primitive is built only when the person asks for one — never because a library lacks it, and never as a change proposed to either. Covers the component's file set, prop API design (semantic props, discriminated modes, controlled values — value/defaultValue/onChange on the web, a Binding on iOS, value + onChange on Android — onChange delivering the value, leftSection/rightSection, generated enums, disabledReason), styling by variants with zero public className or look modifier, tokens through the theme, wrapping the system component instead of redrawing it, headless and compound composition, showcase examples (the showcase is the storybook) and native catalogs, tests, accessibility (hit area, Dynamic Type, contrast, reduced motion) and how an app consumes or extends a primitive. Use it when the person asked for a primitive, or to modify or review one that exists — a Button, Input, Select, Modal, Table, a SwiftUI view or a Compose function of a UI kit — whenever an existing one needs a new variant, size, state or prop, and especially when a request sounds like 'style this differently', 'pass a className', 'pass a modifier to recolour it', 'wrap this component', 'draw a custom control' or 'make a custom version', which are the ways a primitive's contract gets broken. For screens, routes, forms and data surfaces use turystack-frontend-pattern; for the law behind both, turystack-architecture-pattern."
---

# turystack-frontend-primitives-pattern

The **unit grammar** for Turystack UI primitives: how each primitive component
is written — on the web (app-local or in the project's web UI package) and on
the phone (inside `@turystack/native-ui`, or in the project's
`packages/mobile-ui`). One law, spelled for each platform.

**`@turystack/react-ui` and `@turystack/native-ui` are bases, not places to
build.** A product uses the components, props, variants and audiences they
already have, and never completes them on its own. What they lack is solved with
what exists, and the person is told what is missing, with a recommendation
(`turystack-harness` › `HRN-27`). Neither library is changed or proposed a change
to: both change only in the Turystack repository, on their own schedule.

**When this skill applies in a product.** The person asked for a primitive, or
one the project already has is being changed or reviewed. Finisher does it. An
ordinary component of a feature, made of react-ui pieces, is not a primitive: it
is `turystack-frontend-pattern` › `COM-1`, and needs nobody's ok.

**native-ui is a wrapper.** Each `Tury<Name>` calls the system's own component
(SwiftUI on iOS, Material 3 Compose on Android), maps the contract's props onto
it and themes it; its contract is API only, with names, props and defaults at
parity with react-ui (a deliberate gap is declared as `parity` in the contract
entry). A native primitive therefore inherits every law here, and adds the
ones only a phone has: the system wins over the brand, the Page hosts the
bars, back is the system's.

## Where this sits

```text
turystack-architecture-pattern     the portable law (ARC-… ids)
└── turystack-frontend-pattern     the app: features, routes, forms, surfaces
    └── this skill                  one primitive: its contract, styles, tests
```

A primitive is the unit a feature composes with. This skill governs the unit;
the frontend skill governs what is built out of them. When a rule here and a
constitutional law disagree, the constitution wins.

## How to use

1. **Confirm it was asked for, then decide where it lives.** The base may
   already cover it — react-ui on the web, native-ui on the phone: a
   component, a prop, a variant, or a composition of them. If it does, say so.
   If it does not and nobody asked for a primitive, solve the screen with what
   exists and tell the person (`USO-3`). If they asked: web, one app needs it → app-local `src/ui/`; several apps of the project
   need it → the project's `packages/web-ui` (`@repo/web-ui`); native → the
   project's `packages/mobile-ui` (SwiftPM package under `ios/MobileUI/`,
   Gradle module under `android/mobileui/`). **The grammar is identical in
   all of them** — same prop rules, same styling law, spelled natively on the
   phone. `00-overview.md` has the full table. Never copy a react-ui or
   native-ui component to change it (`USO-5`).
2. **Read `00-overview.md` next** — the mental model (contract → styles →
   component → tests → barrel → showcase example) plus the invariants most often broken.
   Keep it in context.
3. **Then read the exact section for what you touch.** Never work from memory of
   these rules; they are dense and they rot. For a brand-new component, read
   every section before producing the first file.

## How a section is written

Each section splits in two, and the split is the point:

- **🌐 Generic pattern** — `Concept → Pattern → Invariants`, each rule with a
  stable id. The **Invariants** table is the portable law and is what a review
  binds to.
- **🛠️ Project-specific** — `Mechanisms → ✅ How to do it → ❌ Never do`, in
  TypeScript · React 19 · headless primitives · tailwind-variants · Tailwind
  CSS v4 for the web, and Swift · SwiftUI · Swift Testing / Kotlin · Jetpack
  Compose Material 3 · JUnit and Compose UI tests for native. A stack swap
  rewrites only this half.

Every Invariants table carries a **Native (iOS · Android)** column: how that
law is spelled in a SwiftUI view and a Compose function, or `web only` when
the law exists only because of the web stack. The law in the *Law* cell holds
on every platform unless the Native cell says otherwise.

`XXX-n` is **constitutional** (it would survive a stack swap); `XXX-Ln` is a
**stack lint** (it exists because of this toolchain and would invert elsewhere —
still enforced here). An item in a **❌ Never do** block is a hard reprove, and
it carries the id it violates. Comments in the examples are didactic — never
copy them into code; the one comment a primitive carries is the doc comment on
its export, with its usage context, and never a law id (`CMP-7`).

Every section opens with a **Rules defined here** line naming the ids it owns,
so you can confirm you opened the right file before reading it. A section
that says `none` states no law of its own — everything in it is cited.

## Routing — read the section for what you touch

| Touching | Read |
|---|---|
| Component folder / files / barrel | `01-component-structure.md` |
| Prop API (names, unions, modes, generics, onChange, parity, text, formatting) | `02-props.md` |
| Styling / variants / theming (tv, tokens, theme in the provider; native Appearance/Spec, style protocols) | `03-styles.md` |
| Composition (headless primitives, compound, asChild, provider; native wrap, Page host, system back) | `04-composition.md` |
| Showcase examples (the showcase is the storybook); native-ui's catalog and captures | `05-stories.md` |
| Component tests | `06-tests.md` |
| Consuming/extending primitives from an app | `07-consumption.md` |
| Accessible name, state exposure, focus, the reason channel of a blocked control, hit area, text size, contrast | `08-accessibility.md` |

`README.md` is the full index.

## Before you finish

1. **Contract first.** Is every value domain a named exported union, and does
   `onChange` deliver the value rather than the DOM event? (`PROP-*`)
2. **No escape hatch.** Are `className` and `style` still absent from the public
   props, with the whole visual resolve internal? (`STY-*`)
3. **File set.** Does the component have the complete set for its context —
   `.tsx`, `.types.ts`, `.test.tsx`, and `index.ts` in a package — and, in the library, a
   showcase example per contract variation — and does a package's barrel export
   component and types? (`CMP-*`, `STB-*`)
4. **Accessible base.** Is every interactive element a headless accessible
   primitive rather than raw HTML, with a name channel, its states exposed and
   a visible focus ring? (`CPS-1`, `AXS-1`, `AXS-2`, `AXS-3`)
5. **State behavior.** Does each state boolean have its compound effect tested —
   `loading` shows an indicator *and* blocks interaction, `disabled` blocks
   `onClick`? (`TST-2`)
   And does an overlay fit the screen, close only the top one and leave without
   flashing other content? (`CPS-9`)
6. **Duplication.** Did this add a primitive react-ui, native-ui or the
   project already has, build one nobody asked for, or touch either library from
   a product? (`USO-*`)
7. **Native.** Does the view wrap the system component instead of drawing it,
   read every colour, radius and face from the theme, take its text from
   props or component messages and its numbers and dates from the library's formatter,
   keep a hit area of 44 pt / 48 dp, survive the largest Dynamic Type and
   font scale without clipping, and hold its rules in an
   `Appearance`/`Spec` table keyed by the generated enums? (`CPS-1`,
   `CPS-6`, `STY-8`, `PROP-13`, `PROP-14`, `AXS-7`, `AXS-8`, `TST-7`)

Each id above carries a gate binding in its Invariants table, and
`turystack-proof` prints this same list with real pass/fail — `manual` bindings
stop for a person to sign. Binding kinds: `turystack-architecture-pattern` ›
`00-overview.md` › *Gate*.

## Ownership rule

This skill answers **how a primitive is written**. The frontend skill answers
**what the app builds with it**. The constitution answers **why the boundary
exists**. When they disagree, that order runs backwards: the constitution wins,
then the frontend skill, then this one.

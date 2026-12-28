# Showcase examples — the contract's living doc

> **Scope:** there is no Storybook in Turystack — no `.storybook`, no `*.stories.tsx`, in react-ui, the showcase, the CLI templates or a generated project. **The showcase is the storybook**: each `@turystack/react-ui` component has one page, `showcase/src/routes/libs/react-ui/components/<slug>.tsx` (or `<slug>/route.tsx` when TanStack Router reserves the name), written in the Turystack repository. A product does not set one up. The living doc of a project primitive (`src/ui/` or `packages/web-ui`) is its `.types.ts` + real usage in the routes (see STB-4).
>
> **Native:** the page's counterpart is native-ui's **catalog** — one in each example app — and the **stills** and **demo** it produces per platform, also written only in the Turystack repository. A `packages/mobile-ui` primitive has no catalog; its living doc is its initializer + real use in the native apps, and an Xcode `#Preview` / Compose `@Preview` beside the view is a developer aid, never the doc.

**Rules defined here:** `STB-1` · `STB-2` · `STB-3` · `STB-4` · `STB-5` · `STB-L1` — the
law is the *Invariants* table below; every ❌ item cites the id it violates.

## 🌐 Generic pattern

### Concept

The showcase page is the contract's **executable documentation**: every variation the contract promises becomes a titled example, rendered by the real library and visually inspectable, next to a props table the compiler holds equal to the contract. Whoever is going to use the component reads the page before the types; whoever reviews a new component or a new variant demands one example per variation the contract promises.

### Pattern

1. One page per exported component, listed in the showcase's component menu.
2. One titled example per variation: the canonical one + one per value of every `variant`/`size` union (several values may share one example when it shows each of them, "All eleven variants"), per state (`loading`, `disabled`, `disabledReason`), per `mode` and per section (`leftSection`/`rightSection`, header, footer).
3. An example is the component as a product places it — real values, the library's own props, local state through a small wrapper when it is controlled; never a playground of knobs.
4. A props table, `<PropsTable props={…} />`, lists the contract's keys — no more, no fewer.

Native: the catalog's `capture(request)` returns the view for every id `capture-variants.mjs` prints (each variant, size and state, plus each declared `captures` entry — the menu open, the keyboard up, the row swiped), applying the request's props; the capture scripts shoot a still per id on iOS and on Android, and a demo GIF walks the component per platform.

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| STB-1 | Every variation the contract promises — each value of a `variant`/`size` union, each state boolean, each `mode`, each section — has a titled example (`<ComponentPreview title>`) on the component's showcase page; a variation without an example is an undocumented contract. Adding a value to the contract adds its example in the same change. Nothing reads the union's values against the examples: the review compares `.types.ts` with the page. | Every id `capture-variants.mjs` prints has a still on **both** platforms, open states included; the capture scripts fail on an id the catalog does not draw, so the run is the coverage check. A prop with nothing to show is `capture: false` in the contract. | `manual` |
| STB-2 | An example is self-contained: the component as a product places it, with realistic values and the library's own props — local state through a small wrapper when the contract is controlled; never knobs, controls or a playground — the example is the doc. | A still is the component as a product places it, with the contract's example values, under the example app's single root (pt-BR format, labels, permissions) — the catalog never pads, aligns, stretches or sets a second provider; a state no prop reaches goes through a capture switch, never a public prop. | `manual` |
| STB-3 | Every exported component is listed in the showcase's component menu (`showcase/src/data/react-ui-components.ts`), in one group of the menu's task taxonomy (what the reader is doing — collecting a date, asking for confirmation), and its entry is `documented` once its page exists — the doc navigation and the public API name the same components. In the Turystack repository the showcase's `check:react-ui-api` fails a menu entry the library does not export, a deprecated alias listed as a component, and an export with no entry. | A catalog belongs to its component's contract group (`actions`, `inputs`, `overlays`…; Android generates them as `ComponentGroups` and walks one per group in its home test) — never a grouping of the catalog's own. | `manual` |
| STB-4 | Examples live in the showcase, in the Turystack repository, for `@turystack/react-ui` only. A project primitive has none; one that a second app comes to need **moves to `packages/web-ui`** — never into react-ui. | The catalog, stills and demos live in `@turystack/native-ui` only. A `packages/mobile-ui` primitive has none — never a catalog entry added to native-ui for it. | `manual` |
| STB-5 | A page's props table equals its contract key for key — no prop the contract lost, none it gained left out — and a page that cannot be compared says why. In the Turystack repository the showcase's `check:preview-props` compiles each table against `keyof <Name>Props` and fails a drifted key, a page that declares no contract, and a table it cannot read; a page in its `SKIP` list is printed on every run as a debt. | The contract entry (`native-ui` contract JSON) is the table: its generated docs and enums come from it, never a hand-kept list. | `manual` |
| STB-L1 | A component's examples and props table sit in its own page, `showcase/src/routes/libs/react-ui/components/<slug>.tsx` (or `<slug>/route.tsx`), built from the site's `ComponentPreview` and `PropsTable`; never a `*.stories.tsx`, a `.storybook` or a story tree in react-ui or in a product. | web only — native-ui's catalogs are `<Name>Catalog.swift` / `<Name>Catalog.kt` in the example apps, found by the apps themselves (no list to edit). | `manual` |

## 🛠️ Project-specific

### Mechanisms

- **STB-L1 / STB-1** — a page is a route of the showcase; each variation is a titled `ComponentPreview`, and the table is handed to `PropsTable` (that call is what `check:preview-props` reads):

```tsx
// showcase/src/routes/libs/react-ui/components/button.tsx
import { Button } from '@turystack/react-ui'

import { ComponentPreview, PropsTable } from '@/components/docs'

const buttonProps = [
  {
    default: '"default"',
    description: 'Visual style of the button.',
    name: 'variant',
    type: '"default" | "outline" | "ghost" | "destructive"',
  },
  {
    default: 'false',
    description: 'Shows a spinner and blocks the click.',
    name: 'loading',
    type: 'boolean',
  },
]

// inside the page
<PropsTable props={buttonProps} />
<ComponentPreview title="All four variants">
  <Button>Default</Button>
  <Button variant="outline">Outline</Button>
  <Button variant="ghost">Ghost</Button>
  <Button variant="destructive">Destructive</Button>
</ComponentPreview>
<ComponentPreview title="Loading">
  <Button loading>Saving</Button>
</ComponentPreview>
```

- **STB-2** — a controlled component (modal, select) gets a small wrapper with its own state, rendered inside the example:

```tsx
function ControlledSelect() {
  const [value, setValue] = useState<string | null>(null)

  return (
    <Select
      mode="single"
      onChange={setValue}
      optionLabel="name"
      optionValue="id"
      options={fruits}
      value={value}
    />
  )
}

<ComponentPreview title="Controlled">
  <ControlledSelect />
</ComponentPreview>
```

- **STB-3 / STB-5** — in the Turystack repository, `pnpm --filter showcase check:react-ui-api` and `check:preview-props` run in the showcase's checks; a new component is listed in `src/data/react-ui-components.ts` under the group of its task, marked `documented` with its page, and declared in the `CONTRACT` map of `scripts/check-preview-props.mjs` (or in `SKIP`, with the reason).

### ✅ How to do it

- One `ComponentPreview` per variation, titled by it: `All eleven variants`, `Text sizes`, `Loading`, `Disabled`, `Block`, `Left and right sections`.
- The table written by reading `<name>.types.ts` and the `defaultVariants`, then held by `check:preview-props`.
- A new variant value lands with its example, its table row and its contract in the same change (`USO-6`).

### ❌ Never do

```tsx
// ❌ STB-2 — a playground of knobs instead of examples
<Playground controls={{ variant: ['default', 'ghost'] }} component={Button} />

// ❌ STB-1 — only the default when the contract promises seven variants

// ❌ STB-L1 — a Storybook file beside the component
// button.stories.tsx
export default { component: Button } satisfies Meta<typeof Button>
```

```swift
// ❌ STB-2 — the catalog placing the still instead of returning the component as a product would
TuryBadge(label: "Novo").padding(40).frame(maxWidth: .infinity, alignment: .leading)

// ❌ STB-1 — an open state shot closed: the Select's options must be presented for its capture
```

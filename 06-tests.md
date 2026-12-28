# Tests — the tested contract

**Rules defined here:** `TST-1` · `TST-2` · `TST-3` · `TST-4` · `TST-5` ·
`TST-6` · `TST-7` · `TST-8` · `TST-9` · `TST-L1` — the law is the *Invariants* table
below; every ❌ item cites the id it violates.

## 🌐 Generic pattern

### Concept

A primitive's test covers the **observable contract**: what each prop promises happens on screen and in the interaction. It renders the way the user sees (by role and accessible name), interacts the way the user interacts (click, typing, keyboard) and asserts the promised effect. Implementation (CSS class, internal DOM structure) stays out — refactoring the look must not break a test.

### Pattern

1. Query by semantics: role + accessible name first; `data-testid` only when there is no semantics.
2. Interaction through real user events (click, typing), never a synthetic handler dispatch.
3. One test block per contract promise: each state boolean, the controlled/uncontrolled pair, the value delivered in `onChange`, each mode.
4. Native splits the same promises in two layers: a **unit test of the pure rules** (`Appearance`/`Spec`, a table keyed by the generated enums) and a **semantics test** that reads the accessibility tree and taps for real.

### Invariants

| ID | Law (one line) | Native (iOS · Android) | Gate |
|---|---|---|---|
| TST-1 | A test asserts behavior observable through the prop contract — never an implementation detail (class string, internal tag, DOM order). Visual variation, when it needs an assert, is checked by a semantic attribute (role, `aria-*`, `data-*`). | The semantics test reads what VoiceOver / TalkBack read — role, label, value, state description, enabled, traits — never the view hierarchy; which token paints a variant is asserted on the `Appearance`/`Spec` rule, never on a rendered pixel or a view type. A test that compares a struct with itself, or the labels with the labels, proves nothing. | `grit:no-implementation-query` |
| TST-2 | Every state boolean has a test of the compound effect: `loading` shows an indicator **and** blocks interaction; `disabled` blocks `onClick`. | The state table (looks disabled, tappable, shows the reason) is unit-tested; the semantics test proves `disabled` takes no tap and `loading` blocks it, with the enabled state exposed. | `test:compound-state` |
| TST-3 | `onChange` is asserted by the **value** delivered (the domain), not by the call itself. | A real tap delivers the domain value through the `Binding` / `onChange`, and the test reads that value — never just "was called". | `manual` |
| TST-4 | A component with `mode`/a discriminated union tests each mode — including the type of the value delivered in each one. | Each mode's initializer / overload is exercised, with the value type it delivers. | `manual` |
| TST-5 | The component's pure util (`.utils.ts`) has its own test, isolated from the render. | `Tury<Name>Appearance` / `<Name>Spec` has its own unit test (Swift Testing; Android JVM, from the theme's default scheme colours), isolated from the view. | `gate:business-file-tested` |
| TST-6 | Interaction in the test uses real user events (click, typing, keyboard) — never a synthetic handler/event dispatch. | iOS a real tap in a UI test when a unit test cannot see it; Android the Compose test's click on the node. A real tap outside the component on an Android device is `tapOnScreen(x, y)`, injected synchronously — never `executeShellCommand("input tap …")`, which returns before the tap lands. | `grit:no-synthetic-event` |
| TST-7 | Per-case rules are a **table keyed by the closed set itself**, so a value added to the set fails a test until it has its rule — never a hand-listed subset of the cases. | The table is keyed by the generated `allCases` (Swift) / `entries` (Kotlin); a new variant, size or tone fails until it has a rule, and iOS and Android apply the same table. Since the key is the enum, no test re-checks the keys against `allCases`. Web: `STY-3`'s union parity. | `manual` |
| TST-8 | A test id is **one string on every platform**, so one scenario drives every app; it is the fallback where there is no semantics, and a container never erases its parts' ids. | `testId` sets `accessibilityIdentifier` (iOS) / `Modifier.testTag` (Android). On iOS a container gets `.accessibilityElement(children: .contain)` before its identifier, so its parts keep their derived ids (`<testId>.cancel`). Web: `data-testid`, only where there is no role. | `manual` |
| TST-9 | A project primitive (`src/ui/`, `packages/web-ui/src/`) is a business file: its implementation and each pure util have their own test, and each file clears 85 % of its lines from its unit tests alone — never from an app's average, never from an E2E. | Same for `packages/mobile-ui`: the view through its semantics test, `Appearance`/`Spec` through its unit test. | `gate:business-file-tested` |
| TST-L1 | Vitest + Testing Library + `user-event`; the `<name>.test.tsx` file placed in the component folder. | Swift Testing in the package's test target (+ an XCUITest when a real tap is needed); Android JVM tests in `src/test` and semantics tests in `src/androidTest`. | `gate:test-file-placement` |

## 🛠️ Project-specific

### Mechanisms

- **TST-L1/1/2/3** — the `Button` test pattern:

```tsx
// button.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'

import { Button } from './button'

describe('Button', () => {
  it('fires onClick', async () => {
    const onClick = vi.fn()
    render(<Button onClick={onClick}>Save</Button>)

    await userEvent.click(screen.getByRole('button', { name: 'Save' }))

    expect(onClick).toHaveBeenCalledTimes(1)
  })

  it('blocks interaction while loading', async () => {
    const onClick = vi.fn()
    render(
      <Button loading onClick={onClick}>
        Save
      </Button>,
    )

    const button = screen.getByRole('button')
    expect(button).toBeDisabled()

    await userEvent.click(button)
    expect(onClick).not.toHaveBeenCalled()
  })
})
```

- **TST-3/4** — the domain value in the assert:

```tsx
it('delivers the selected value', async () => {
  const onChange = vi.fn()
  render(
    <Select
      mode="single"
      onChange={onChange}
      optionLabel="name"
      optionValue="id"
      options={[{ id: 'a1', name: 'Apple' }]}
    />,
  )

  await userEvent.click(screen.getByRole('combobox'))
  await userEvent.click(screen.getByRole('option', { name: 'Apple' }))

  expect(onChange).toHaveBeenCalledWith('a1')
})
```

- **TST-5/7 (native)** — the rules table, read from production, keyed by the generated enum:

```swift
// TuryBadgeTests.swift
private let toneColor: [TuryTone: TuryColor] = [
  .neutral: .mutedForeground,
  .primary: .primary,
  .info: .info,
  .success: .success,
  .warning: .warning,
  .destructive: .destructive,
]

@Test("Every contract tone has its colour", arguments: TuryTone.allCases)
func tones(tone: TuryTone) throws {
  let expected = try #require(toneColor[tone], "no colour for \(tone)")
  #expect(TuryBadgeAppearance.color(of: tone) == expected)
}
```

### ✅ How to do it

- `screen.getByRole('button', { name: 'Save' })` — semantics first.
- `data-testid` on the root when the component has no natural role (e.g.: `Skeleton`).
- Controlled/uncontrolled pair: one test with a fixed `value` (does not change on its own) and one with `defaultValue` (changes internally).

### ❌ Never do

```tsx
// ❌ TST-1 — asserting a CSS class
expect(button.className).toContain('bg-primary')

// ❌ TST-1 — asserting internal structure
expect(container.querySelector('div > span > svg')).toBeTruthy()

// ❌ TST-3 — asserting only the call, without the value
expect(onChange).toHaveBeenCalled()

// ❌ TST-6 — synthetic interaction instead of user-event
fireEvent.click(button)

// ❌ TST-9 — a project primitive held up by the screens that use it
// packages/web-ui/src/ui/status-pill/ with no status-pill.test.tsx, "covered" by the console's E2E
```

```swift
// ❌ TST-7 — a hand-listed subset: a new tone slips through untested
@Test(arguments: [TuryTone.primary, .success, .destructive])
func tones(tone: TuryTone) { … }
```

```kotlin
// ❌ TST-1 — reading a rendered pixel instead of the Spec rule
val pixel = composeRule.onNodeWithTag("badge").captureToImage().toPixelMap()[4, 4]

// ❌ TST-6 — a shell tap that returns before it lands
instrumentation.uiAutomation.executeShellCommand("input tap 200 400")
```

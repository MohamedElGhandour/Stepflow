<div align="center">

# Stepflow

**Product tours and onboarding walkthroughs for React.**

![Stepflow running a tour in a React dashboard: a highlighted row of numbers with a step card below it](./doc/assets/hero.png)

[![npm version](https://img.shields.io/npm/v/@mohamedelghandour/stepflow?color=ffb43d&labelColor=171c1f)](https://www.npmjs.com/package/@mohamedelghandour/stepflow)
[![CI status](https://img.shields.io/github/actions/workflow/status/MohamedElGhandour/Stepflow/ci.yml?branch=main&label=CI&labelColor=171c1f)](https://github.com/MohamedElGhandour/Stepflow/actions/workflows/ci.yml)
![3.4 kB minified and gzipped](https://img.shields.io/badge/min%2Bgzip-3.4%20kB-ffb43d?labelColor=171c1f)
[![MIT license](https://img.shields.io/badge/license-MIT-ffb43d?labelColor=171c1f)](./LICENSE)

[**Live demo**](https://mohamedelghandour.github.io/Stepflow/demo/) · [**Documentation**](https://mohamedelghandour.github.io/Stepflow/) · [**Changelog**](./CHANGELOG.md) · [**Migrating from 1.x**](./MIGRATION.md)

</div>

## Why Stepflow

- **Small.** 3.4 kB min+gzip, with no runtime dependencies.
- **Yours to control.** One component and a `run` prop. Nothing renders while it is off.
- **The page stays usable.** The overlay never blocks clicks, so a step can ask the user to press the real button.
- **Safe async steps.** `onNext` can wait for a request or reject bad input, and Skip and Escape still work while it does.
- **Accessible.** A labelled dialog with focus handling, keyboard navigation and reduced-motion support.
- **Headless when you need it.** `useTour` gives you the logic, and you draw the card.

## Install

```bash
npm install @mohamedelghandour/stepflow
```

Requires React 18 or 19. React and React DOM are peer dependencies — Stepflow adds no runtime dependencies of its own.

## Quick start

```tsx
import { useRef, useState } from "react";
import { Stepflow, type Step } from "@mohamedelghandour/stepflow";
import "@mohamedelghandour/stepflow/styles.css";

export function App() {
  const saveRef = useRef<HTMLButtonElement>(null);
  const [run, setRun] = useState(false);

  const steps: Step[] = [
    { title: "Welcome", content: "Let's walk through the editor." },
    { target: saveRef, title: "Save", content: "Your work is saved here." },
    { target: "#sidebar", title: "Sidebar", content: "Everything else lives here." },
  ];

  return (
    <>
      <button onClick={() => setRun(true)}>Start tour</button>
      <button ref={saveRef}>Save</button>
      <aside id="sidebar">…</aside>

      <Stepflow steps={steps} run={run} onComplete={() => setRun(false)} onCancel={() => setRun(false)} />
    </>
  );
}
```

Three things to know up front:

- **`run` is yours to control.** Stepflow renders nothing while it is false. Flip it back in `onComplete` / `onCancel`.
- **Targets take a ref, a selector, or nothing.** A ref survives refactors; a step with no target is centered, which is what you want for an intro or an outro.
- **`content` is a React node.** Pass JSX, components, translated strings — anything. There is no HTML-string escape hatch, so there is no XSS surface.

## Props

| Prop | Type | Default | Notes |
| --- | --- | --- | --- |
| `steps` | `Step[]` | — | Required. |
| `run` | `boolean` | `false` | The tour is mounted while true. |
| `labels` | `{ next, prev, cancel, complete }` | `Next` / `Back` / `Skip` / `Done` | |
| `showPrev` / `showCancel` | `boolean` | `true` | |
| `overlay` | `boolean \| { opacity, closeOnClick }` | `true`, `0.3`, `false` | `false` keeps the ring, drops the dimming. |
| `highlightColor` | `string` | `rgba(0, 0, 0, 0.8)` | |
| `keyboard` | `boolean` | `true` | Arrow keys. Ignored while focus is in a text field. |
| `escapeToCancel` | `boolean` | `true` | |
| `lockScroll` | `boolean` | `true` | |
| `progress` | `"dots" \| "counter" \| "of" \| "percentage" \| "none" \| (current, total) => ReactNode` | `"dots"` | |
| `progressPosition` | `"header" \| "body" \| "inline"` | `"body"` | |
| `scrollBehavior` | `ScrollBehavior` | `"smooth"` | Passed to `scrollIntoView`. |
| `className` | `string` | — | Added to the card. |
| `container` | `HTMLElement \| null` | `document.body` | Portal host. |

Callbacks: `onStart`, `onStepChange`, `onNext`, `onPrev`, `onComplete`, `onCancel`, `onError`. Each receives `(step, index)`. `onNext` / `onPrev` may return a promise. Next and Back are disabled until it settles, while Skip and Escape still cancel. Throwing aborts the move.

Each step takes `target`, `title`, `content`, `onNext` and `onPrev`, all optional.

## Headless

`useTour` is the state machine without the UI, for a fully custom card:

```tsx
import { useTour } from "@mohamedelghandour/stepflow";

const tour = useTour(steps, run, { onComplete: () => setRun(false) });
// tour.step, tour.index, tour.isFirst, tour.isLast, tour.busy
// tour.next(), tour.prev(), tour.complete(), tour.cancel()
```

## Documentation

| Guide | What it covers |
| --- | --- |
| [Quick start](./doc/getting-started/quick-start.md) | Install Stepflow and run a first tour |
| [Configuration](./doc/guides/configuration.md) | Every prop and callback |
| [Styling and theming](./doc/guides/styling-and-theming.md) | Class names, colours and dark cards |
| [Accessibility](./doc/guides/accessibility.md) | Focus, keyboard and screen readers |
| [Recipes](./doc/examples/common-recipes.md) | Ready-made patterns for common tours |
| [API reference](./doc/api/index.md) | `<Stepflow />`, `useTour` and the types |

Browse everything on the [documentation site](https://mohamedelghandour.github.io/Stepflow/).

## Requirements

- React 18 or 19, and a real browser DOM.
- Safe to import in SSR (Next.js, Remix, Astro): the component renders `null` on the server and every DOM read happens inside an effect.

## Contributing

Bug reports and pull requests are welcome. Start with the [contributing guide](./doc/developers/contributing.md), and report security problems [privately](./SECURITY.md).

## License

[MIT](./LICENSE) © Mohamed Elghandour

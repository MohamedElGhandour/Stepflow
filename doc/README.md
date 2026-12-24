# Stepflow Documentation

[Home](README.md)

Stepflow renders product tours and onboarding walkthroughs in React. You render one component, `<Stepflow steps={steps} run={run} />`, and control when it runs. This documentation tracks the repository source and the TypeScript types in `src/`.

![Stepflow running a tour in a React dashboard: a highlighted row of numbers with a step card below it](./assets/hero.png)

Start with [Installation](./getting-started/installation.md), then [Quick Start](./getting-started/quick-start.md). Coming from 1.x? Read [Migrating from 1.x to 2.0](../MIGRATION.md) first — the vanilla `start()` API is gone.

## Table of contents

- Getting started
  - [Installation](./getting-started/installation.md)
  - [Quick Start](./getting-started/quick-start.md)
- Core concepts
  - [Mental Model](./core-concepts/mental-model.md)
  - [Steps and Targets](./core-concepts/steps-and-targets.md)
  - [Positioning and Overlay](./core-concepts/positioning-and-overlay.md)
- Guides
  - [Configuration](./guides/configuration.md)
  - [Styling and Theming](./guides/styling-and-theming.md)
  - [Accessibility](./guides/accessibility.md)
- Features
  - Steps: [Overview](./features/steps/overview.md) · [Options](./features/steps/options.md) · [API](./features/steps/api.md) · [Examples](./features/steps/examples.md)
  - Tooltip: [Overview](./features/tooltip/overview.md) · [Options](./features/tooltip/options.md) · [API](./features/tooltip/api.md) · [Examples](./features/tooltip/examples.md)
  - Overlay and Highlight: [Overview](./features/overlay-and-highlight/overview.md) · [Options](./features/overlay-and-highlight/options.md) · [API](./features/overlay-and-highlight/api.md) · [Examples](./features/overlay-and-highlight/examples.md)
  - Navigation: [Overview](./features/navigation/overview.md) · [Options](./features/navigation/options.md) · [API](./features/navigation/api.md) · [Examples](./features/navigation/examples.md)
  - Progress Indicator: [Overview](./features/progress-indicator/overview.md) · [Options](./features/progress-indicator/options.md) · [API](./features/progress-indicator/api.md) · [Examples](./features/progress-indicator/examples.md)
- API reference
  - [API Index](./api/index.md)
  - [`Stepflow`](./api/stepflow.md)
  - [`useTour`](./api/use-tour.md)
- Examples
  - [Hello World](./examples/hello-world.md)
  - [Common Recipes](./examples/common-recipes.md)
  - [Advanced Recipes](./examples/advanced-recipes.md)
- Developers
  - [Contributing](./developers/contributing.md)
  - [Building](./developers/building.md)
  - [Architecture](./developers/architecture.md)
- Project
  - [Migrating from 1.x to 2.0](../MIGRATION.md)
  - [Changelog](../CHANGELOG.md)

---

<div style="display:flex; justify-content:flex-end;">
  <div>Next: <a href="getting-started/installation.md">Installation</a></div>
</div>

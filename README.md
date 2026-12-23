# VOLT Running


[![Quality checks](https://github.com/mohamedeleiwa/volt-running/actions/workflows/quality.yml/badge.svg)](https://github.com/mohamedeleiwa/volt-running/actions/workflows/quality.yml)

![VOLT Running](assets/images/volt.webp)

**Interactive shoe finder and cart experience** by [Mohamed Eleiwa](https://github.com/mohamedeleiwa).

[Live demo](https://mohamedeleiwa.github.io/volt-running/) · [Portfolio](https://mohamedeleiwa.github.io/portfolio/)

Guided product discovery, filtering, sorting, size-aware cart state and Local Storage persistence.

> Concept project with a fictional brand and sample data. The interface and interaction logic are fully testable in the browser; no real order, booking or payment is processed.

## Features

- Guided shoe finder by surface, goal and pace
- Category filtering and price sorting
- Product detail pages with size selection
- Cart quantities kept separate by model and size
- Local Storage persistence
- Responsive, keyboard-visible and reduced-motion-aware UI

## Decision log

- **Problem:** Too many models create choice overload.
- **Decision:** A guided finder comes before the classic filter wall.
- **Detail:** The same shoe in two sizes remains two distinct cart lines.

## Stack

HTML · CSS · JavaScript · Responsive Design · Local Storage where relevant

## Run locally

```bash
npm start
```

Then open the local address shown in the terminal. A static server is recommended so fonts and assets load consistently.

## Quality checks

```bash
npm test
```

The check validates JavaScript syntax, required document structure and local asset references. GitHub Actions runs it on every push and pull request.

## Project structure

```text
assets/css/      Typography, shared experience and project styles
assets/js/       Shared interaction helpers and project logic
assets/images/   Project imagery and mark
assets/fonts/    Bundled web fonts
scripts/         Dependency-free quality checks
docs/            Font licence texts
```

## Licence

MIT for the project code. Bundled fonts and third-party assets retain their own licences.

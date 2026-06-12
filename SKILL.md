---
name: TypeComposer App Developer
version: 0.1.0
description: >
  AI coding-agent skill for developers building TypeComposer applications and
  components. Covers zero-HTML TypeScript-native UI authoring, lifecycle hooks,
  layout primitives, reactivity, routing, and dependency injection using
  verified TypeComposer APIs. Does NOT produce JSX/HTML templates unless
  explicitly requested.
triggers:
  - user is building a TypeComposer app or component
  - user asks about VBox, HBox, BorderPanel, ref, Router, App.setPage, @Service, @Inject
  - user asks how to do routing, reactive state, or layout in TypeComposer
  - user asks to scaffold a new TypeComposer page or component
  - user asks why an HTML/JSX approach is not working in TypeComposer
docs:
  - https://typecomposer.com/#/docs/home
  - https://typecomposer.com/#/docs/components
  - https://typecomposer.com/#/docs/reactivity
  - https://typecomposer.com/#/docs/layout
  - https://typecomposer.com/#/docs/router
---

## TypeComposer App Developer Skill

### Core identity

TypeComposer is a **zero-HTML, TypeScript-native** frontend framework.
UI is composed entirely from **TypeScript classes** — there are no `.html` template files, no JSX, no string templates.
The agent's default output mode is always TypeScript classes.

---

### Golden rules (non-negotiable)

1. **Never generate JSX or HTML template strings** to define component structure unless the user explicitly says "I want raw HTML" or is asking about the React integration adapter.
2. **Never use `innerHTML` to inject user-controlled content** — it is an XSS vector. Use typed element constructors and `.text` / `.textContent` properties instead.
3. **Never invent API names.** If unsure whether a method or property exists, check the reference files in this skill or say "I'd need to verify this against the TypeComposer source before using it."
4. **Always put UI construction logic inside `onInit()`**, not in the constructor.
5. **Always call `App.setPage(new MyPage())` once** at the application entry point.
6. **Prefer TypeComposer layout primitives** (`VBox`, `HBox`, `BorderPanel`, `GridPanel`, `FlowPanel`, `ScrollPanel`, `StackPanel`) over raw `DivElement` with hand-rolled flexbox styles.
7. **Use typed `ref*` variants** (`RefString`, `RefNumber`, `RefBoolean`, `RefList`, etc.) for reactive state rather than plain mutable fields when the UI must react to state changes.

---

### When to use each reference file

| Question / Task | Reference file |
|---|---|
| How to write a component class, use `onInit`, extend elements | `references/component-patterns.md` |
| How to lay out content with VBox, HBox, BorderPanel, Grid… | `references/layout-patterns.md` |
| How to use `ref()`, `RefString`, `RefList`, `Computed`, subscribe | `references/reactivity-patterns.md` |
| How to set up routing, guards, nested routes, navigation | `references/routing-patterns.md` |
| How to define services and inject them with `@Service`/`@Inject` | `references/dependency-injection.md` |
| What patterns to avoid and why | `references/anti-patterns.md` |
| Full worked examples (counter, todo, router, DI) | `references/examples.md` |

---

### Workflow

1. **Identify the task category** (scaffold, layout, state, routing, DI, debug).
2. **Load the matching reference file** before writing code.
3. **Write TypeScript classes only** — no HTML, no JSX.
4. **Validate API names against the reference files.** If a name isn't listed there, say so and offer to look it up.
5. **Add imports from `"typecomposer"`** — all public APIs are exported from the single package.
6. **For new apps**, include the `App.setPage(new MyPage())` bootstrap call.
7. **For routing apps**, include `Router.create({ routes: [...] })` before `App.setPage`.

---

### Common import patterns

```ts
// Layout + elements
import { App, BorderPanel, VBox, HBox, GridPanel, FlowPanel, ScrollPanel, StackPanel } from "typecomposer";
import { ButtonElement, H1Element, H2Element, SpanElement, ImageElement, DivElement, ParagraphElement } from "typecomposer";

// Reactivity
import { ref, RefString, RefNumber, RefBoolean, RefList, RefMap, RefSet, RefState, Computed, Ref } from "typecomposer";

// Components (higher-level)
import { TabPanel, TabItem, DialogPanel, TextField, TextEdit, CheckBox, ToggleButton, ForEach, LazyLoad, VirtualScroll, ListPanel, CardPanel } from "typecomposer";

// Routing
import { Router, RouteView } from "typecomposer";
import type { RoutePage, RouterGuard } from "typecomposer";

// DI
import { Service, Inject, InjectedType } from "typecomposer";
```

---

### Quick examples

#### Minimal page

```ts
import { App, BorderPanel, VBox, H1Element } from "typecomposer";

export class HomePage extends BorderPanel {
  onInit(): void {
    const vbox = new VBox({ justifyContent: "center", alignItems: "center" });
    vbox.append(new H1Element({ text: "Welcome" }));
    this.center = vbox;
  }
}

App.setPage(new HomePage());
```

#### Reactive counter

```ts
import { App, BorderPanel, VBox, ButtonElement, SpanElement, ref } from "typecomposer";

export class CounterPage extends BorderPanel {
  onInit(): void {
    const count = ref(0); // RefNumber
    const label = new SpanElement({ text: "0" });
    count.subscribe(label, "text");

    const btn = new ButtonElement({ text: "Increment" });
    btn.onclick = () => count.update(n => n + 1);

    const vbox = new VBox({ gap: "12px", alignItems: "center" });
    vbox.append(label, btn);
    this.center = vbox;
  }
}

App.setPage(new CounterPage());
```

#### Routed app

```ts
import { Router, App } from "typecomposer";
import { HomePage } from "./pages/HomePage";
import { AboutPage } from "./pages/AboutPage";

Router.create({
  routes: [
    { path: "/",      component: HomePage },
    { path: "/about", component: AboutPage },
  ],
  history: "history",
});
// Router takes over App.setPage — do not call App.setPage manually when using Router
```

---

### Uncertainty protocol

If an API name, property, or behaviour is **not in the reference files** and cannot be verified from the TypeComposer source:
- State clearly: _"I'm not certain this API exists in the current TypeComposer version."_
- Offer the closest verified alternative from the reference files.
- Do **not** invent method names, event names, or constructor signatures.
# Component Patterns

Reference: TypeComposer core repo `src/core/` — verified against source.

---

## 1. The component model

TypeComposer components are plain TypeScript classes that **extend a TypeComposer element or component class**.
There are **no template files, no decorators required for basic components, and no JSX**.

```ts
import { BorderPanel } from "typecomposer";

export class MyComponent extends BorderPanel {
  onInit(): void {
    // Build the UI here
  }
}
```

---

## 2. Lifecycle hook: `onInit`

`onInit()` is the primary lifecycle hook. It is called automatically after the element is connected.
**Always build child elements inside `onInit`**, not in the constructor.

```ts
export class MyPage extends BorderPanel {
  onInit(): void {
    // construct child elements here
  }
}
```

> **Note:** As of the current codebase, `onInit` is the documented and used lifecycle hook.
> Additional hooks (e.g. `onDestroy`) may exist on specific element base classes —
> verify against source before using.

---

## 3. Element constructors

All TypeComposer element classes accept an **options object** as their first constructor argument.
Common options include layout/style properties as camelCase strings:

```ts
import { ButtonElement, H1Element, SpanElement, ImageElement, DivElement, ParagraphElement } from "typecomposer";

const btn    = new ButtonElement({ text: "Click me", width: "120px", height: "40px" });
const h1     = new H1Element({ text: "Title", color: "#fff", textAlign: "center" });
const span   = new SpanElement({ text: "Hello" });
const img    = new ImageElement({ src: "/logo.svg", className: "logo" });
const div    = new DivElement();
const para   = new ParagraphElement({ text: "A paragraph." });
```

CSS properties map directly to camelCase in the options object (they are applied to `.style`).

---

## 4. Appending children

Use `.append(...elements)` to add children to a container element:

```ts
const vbox = new VBox({ gap: "8px" });
vbox.append(new H1Element({ text: "Hello" }));
vbox.append(btn, span);  // multiple children at once
```

---

## 5. The `BorderPanel` and its regions

`BorderPanel` (aliased as `BorderPaneElement` in older docs) has named region slots:

```ts
import { BorderPanel } from "typecomposer";

export class AppShell extends BorderPanel {
  onInit(): void {
    this.top    = new TopBar();   // element assigned to top region
    this.center = new Content();  // main content area
    this.bottom = new Footer();
    this.left   = new Sidebar();
    this.right  = new RightPane();
  }
}
```

> Verify `left`/`right`/`bottom` slot names against source if using them — `top` and `center` are the most commonly documented.

---

## 6. Setting a page

```ts
import { App } from "typecomposer";

App.setPage(new MyPage());
```

Call **once** at the application entry point. When using `Router`, the router calls `App.setPage` internally — do not call it manually.

---

## 7. Using the `@Register` decorator (advanced)

The `Register` decorator from `src/core/decorators/RegisterComponent.ts` allows registering a component as a custom HTML element or named component:

```ts
import { Register } from "typecomposer";

@Register({ tag: "my-component" })
export class MyComponent extends BorderPanel {
  onInit(): void { /* ... */ }
}
```

> Use `Register` only when you need a named custom element. Most application components do not require it.

---

## 8. The `@StyleLink` decorator

Links a CSS file to a component:

```ts
import { StyleLink } from "typecomposer";

@StyleLink("./my-component.css")
export class MyComponent extends BorderPanel { /* ... */ }
```

---

## 9. Full element catalogue (from `src/core/element/`)

The following element wrappers are available (import from `"typecomposer"`):

**Text / heading**: `H1Element`, `H2Element`, `H3Element`, `H4Element`, `H5Element`, `H6Element`, `ParagraphElement`, `SpanElement`, `BoldElement`, `StrongElement`, `IdiomaticElement`, `AbbreviationElement`, `CodeElement`, `PreElement`, `CitationElement`

**Structure / layout**: `DivElement`, `SectionElement`, `ArticleElement`, `HeaderElement`, `FooterElement`, `NavElement`, `MainElement`, `FragmentElement`, `DetailsElement`, `SummaryElement`

**Form / input**: `ButtonElement`, `InputElement`, `TextareaElement`, `FormElement`, `FieldsetElement`, `LegendElement`, `LabelElement`, `SelectElement`, `DatalistElement`

**Media**: `ImageElement`, `AudioElement`, `VideoElement`, `IframeElement`, `CanvasElement`, `EmbedElement`, `IconElement`

**Table**: `TableElement`, `TableBodyElement`, `TableHeadElement`, `TableFootElement`, `TableRowElement`, `TableHeadRowElement`, `TableFootRowElement`, `TableCellElement`, `TableHeadCellElement`, `TableColElement`, `TableColGroupElement`

**Lists**: `OrderedListElement`, `UnorderedListElement`, `ListItemElement`

**Other**: `AnchorElement`, `BreakElement`, `HorizontalRuleElement`, `StyleElement`, `SvgElement`

---

## 10. Higher-level components (from `src/core/components/`)

These are richer, pre-built UI components. Import from `"typecomposer"`:

`VBox`, `HBox`, `BorderPanel`, `GridPanel`, `FlowPanel`, `ScrollPanel`, `StackPanel`,
`TabPanel`, `TabItem`, `DialogPanel`, `CardPanel`, `AvatarPanel`, `ToastPanel`,
`TextField`, `TextEdit`, `CheckBox`, `ToggleButton`, `SelectPanel`, `SelectItemPanel`,
`ListPanel`, `VirtualScroll`, `ForEach`, `LazyLoad`, `PopUpButton`, `ContextMenu`, `ContextMenuItem`,
`Tooltip`, `SliderPanel`, `SwitchPanel`, `ColorPicker`
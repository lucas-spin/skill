# Layout Patterns

Reference: `src/core/components/` — verified against source.

TypeComposer provides a set of **declarative layout container components** that replace hand-rolled flexbox/grid divs.
Always prefer these over `new DivElement()` with ad-hoc style properties.

---

## VBox — vertical stack

`VBox` stacks children vertically (flex-column).

```ts
import { VBox, H1Element, ParagraphElement } from "typecomposer";

const vbox = new VBox({
  gap: "16px",
  padding: "24px",
  alignItems: "center",    // CSS alignItems
  justifyContent: "flex-start",
  width: "100%",
});

vbox.append(new H1Element({ text: "Title" }));
vbox.append(new ParagraphElement({ text: "Body text." }));
```

---

## HBox — horizontal row

`HBox` stacks children horizontally (flex-row).

```ts
import { HBox, ButtonElement, SpanElement } from "typecomposer";

const hbox = new HBox({
  gap: "8px",
  alignItems: "center",
  justifyContent: "flex-end",
  width: "100%",
});

hbox.append(new SpanElement({ text: "Label:" }));
hbox.append(new ButtonElement({ text: "Go" }));
```

---

## BorderPanel — five-region layout

`BorderPanel` provides `top`, `center`, `bottom`, `left`, `right` slot assignments.
This is the most common base class for page-level components.

```ts
import { App, BorderPanel, VBox, HBox, SpanElement } from "typecomposer";

export class AppShell extends BorderPanel {
  onInit(): void {
    const header = new HBox({ padding: "12px", backgroundColor: "#1a1a2e" });
    header.append(new SpanElement({ text: "My App", color: "#fff" }));
    this.top    = header;
    this.center = new MainContent();
  }
}

App.setPage(new AppShell());
```

---

## GridPanel — CSS grid

`GridPanel` maps to CSS Grid. Use `gridTemplateColumns`, `gridTemplateRows`, `gap`.

```ts
import { GridPanel, CardPanel } from "typecomposer";

const grid = new GridPanel({
  gridTemplateColumns: "repeat(3, 1fr)",
  gap: "16px",
  padding: "24px",
});

for (let i = 0; i < 9; i++) {
  grid.append(new CardPanel());
}
```

---

## FlowPanel — wrapping flex

`FlowPanel` is a wrapping flex container (like flexWrap: wrap).

```ts
import { FlowPanel, ButtonElement } from "typecomposer";

const flow = new FlowPanel({ gap: "8px", padding: "16px" });
["Alpha", "Beta", "Gamma"].forEach(label =>
  flow.append(new ButtonElement({ text: label }))
);
```

---

## ScrollPanel — scrollable region

`ScrollPanel` wraps its content in an overflow-auto container.

```ts
import { ScrollPanel, VBox, ParagraphElement } from "typecomposer";

const scroll = new ScrollPanel({ height: "400px" });
const inner  = new VBox({ gap: "8px" });
for (let i = 0; i < 50; i++) {
  inner.append(new ParagraphElement({ text: `Item ${i}` }));
}
scroll.append(inner);
```

---

## StackPanel — z-axis stack (layers)

`StackPanel` overlays children (position: relative/absolute layering).

```ts
import { StackPanel, DivElement, ImageElement } from "typecomposer";

const stack = new StackPanel({ width: "300px", height: "200px" });
stack.append(new ImageElement({ src: "/bg.jpg", width: "100%", height: "100%" }));
stack.append(new DivElement()); // overlay
```

---

## TabPanel + TabItem

```ts
import { TabPanel, TabItem, VBox, SpanElement } from "typecomposer";

const tabs = new TabPanel();

const tab1 = new TabItem({ label: "Overview" });
tab1.append(new SpanElement({ text: "Overview content" }));

const tab2 = new TabItem({ label: "Details" });
tab2.append(new SpanElement({ text: "Details content" }));

tabs.append(tab1, tab2);
```

---

## ForEach — reactive list rendering

`ForEach` renders a list of items reactively from a `RefList`.

```ts
import { ForEach, VBox, SpanElement, ref } from "typecomposer";

const items = ref(["Apple", "Banana", "Cherry"]); // RefList<string>

const list = new ForEach(items, (item: string) => {
  return new SpanElement({ text: item });
});

const vbox = new VBox({ gap: "4px" });
vbox.append(list);
```

---

## VirtualScroll — performant large lists

For large datasets, use `VirtualScroll` instead of rendering all items:

```ts
import { VirtualScroll } from "typecomposer";

const scroll = new VirtualScroll({
  items: myLargeArray,
  itemHeight: 48,
  renderItem: (item) => new SpanElement({ text: item.name }),
});
```

> Verify `VirtualScroll` constructor signature against the current source before use.

---

## Layout sizing conventions

TypeComposer style options accept standard CSS string values:

```ts
new VBox({ width: "100%", height: "100vh", maxWidth: "960px", margin: "0 auto" })
new ButtonElement({ width: "120px", height: "40px", padding: "8px 16px" })
```

All CSS property names are **camelCase** in the options object (same as `element.style`).
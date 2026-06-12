# Anti-Patterns

Patterns that **must be avoided** when writing TypeComposer applications, and why.

---

## ❌ 1. Generating JSX or HTML templates

**Wrong:**
```tsx
// TypeComposer does NOT use JSX or template strings
const ui = <div class="container"><h1>Hello</h1></div>;
// or
element.innerHTML = `<div><h1>Hello</h1></div>`;
```

**Why:** TypeComposer is zero-HTML. The framework's entire composition model is TypeScript classes and element constructors. There are no template files, no JSX, no `*.html` imports.

**Correct:**
```ts
const container = new DivElement({ className: "container" });
container.append(new H1Element({ text: "Hello" }));
```

---

## ❌ 2. Using `innerHTML` with user-controlled content

**Wrong:**
```ts
const message = getUserMessage(); // could be "<script>..."
element.innerHTML = message; // XSS vulnerability
```

**Why:** `innerHTML` is an XSS vector. Inserting unsanitized user content via `innerHTML` allows script injection.

**Correct:**
```ts
const span = new SpanElement();
span.textContent = getUserMessage(); // safely sets text, no HTML parsing
// or
span.text = getUserMessage();        // if the element supports the .text property
```

If you genuinely need to render a safe HTML string (e.g. sanitized rich text), use a dedicated sanitization library and set `innerHTML` on a controlled, isolated element with a clear comment explaining the trust boundary.

---

## ❌ 3. React mental-model leakage

**Wrong — React-style thinking:**
```ts
// ❌ Do NOT do this: useEffect, useState, hooks, functional components
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

**Why:** TypeComposer is not React. There are no hooks, no functional components, no render cycles, no virtual DOM. The reactivity model is `ref()` + `.subscribe()`.

**Correct:**
```ts
export class CounterPage extends BorderPanel {
  onInit(): void {
    const count = ref(0);
    const btn = new ButtonElement({ text: "0" });
    count.subscribe(btn, "text");
    btn.onclick = () => count.update(n => n + 1);
    this.center = btn;
  }
}
```

---

## ❌ 4. Ad-hoc DOM trees with `DivElement` where layout primitives exist

**Wrong:**
```ts
const wrapper = new DivElement();
wrapper.style.display = "flex";
wrapper.style.flexDirection = "column";
wrapper.style.gap = "16px";
wrapper.style.alignItems = "center";
```

**Why:** TypeComposer has `VBox`, `HBox`, `GridPanel`, `FlowPanel`, etc. that express layout intent declaratively and are more readable and maintainable.

**Correct:**
```ts
const wrapper = new VBox({ gap: "16px", alignItems: "center" });
```

Use `DivElement` only when you genuinely need a raw `<div>` with no layout semantics, or when no higher-level primitive fits.

---

## ❌ 5. Calling `App.setPage()` multiple times or alongside `Router`

**Wrong:**
```ts
Router.create({ routes: [...] });
App.setPage(new HomePage()); // ❌ conflicts with Router
```

**Why:** `Router` calls `App.setPage` internally. Calling it again outside the router will overwrite the routed page.

**Correct:**
```ts
// Without router: call once
App.setPage(new HomePage());

// With router: never call App.setPage manually
Router.create({ routes: [...], history: "history" });
```

---

## ❌ 6. Putting UI construction in the constructor

**Wrong:**
```ts
export class MyPage extends BorderPanel {
  constructor() {
    super();
    this.center = new VBox(); // ❌ too early — element not yet connected
  }
}
```

**Why:** TypeComposer initialises the element lifecycle after construction. Use `onInit()`.

**Correct:**
```ts
export class MyPage extends BorderPanel {
  onInit(): void {
    this.center = new VBox();
  }
}
```

---

## ❌ 7. Inventing API names

**Wrong:**
```ts
// ❌ These do not exist — do not assume Angular/Vue/React naming
component.ngOnInit();
component.mounted();
component.created();
component.$watch("count", ...);
```

**Why:** TypeComposer has its own API surface. Using Angular, Vue, or React method names will cause runtime errors.

**Correct:** Use `onInit()` for lifecycle, `ref().subscribe()` for watching state changes.

---

## ❌ 8. Subscribing without cleanup on long-lived components

**Wrong:**
```ts
export class MyPage extends BorderPanel {
  onInit(): void {
    someGlobalRef.subscribe(() => this.doSomething()); // ❌ never unsubscribed
  }
}
```

**Why:** If the component is destroyed and recreated, old subscriptions may leak memory.

**Correct:**
```ts
import { Ref } from "typecomposer";

// Unsubscribe all when component is done (e.g. in a destroy hook if available)
Ref.unsubscribeAll(this);

// Or keep a reference to the handler and unsubscribe manually
const handler = () => this.doSomething();
someGlobalRef.subscribe(handler);
// later:
someGlobalRef.unsubscribe(handler);
```

---

## ❌ 9. Using `refObject` when you need deep reactivity

**Wrong:**
```ts
// refObject wraps the value without deep proxy observation
const state = refObject({ user: { name: "Alice" } });
state.value.user.name = "Bob"; // ❌ will NOT trigger subscribers
```

**Why:** `refObject` creates a shallow reactive wrapper. Nested property assignments bypass the reactive system.

**Correct:**
```ts
// Use ref() for deep observation
const state = ref({ user: { name: "Alice" } });
// Mutate via .update() to trigger subscribers
state.update(s => { s.user.name = "Bob"; return s; });
```

---

## ❌ 10. Broad, unverified API usage

**Wrong:**
```ts
// ❌ Do not assume these exist without checking
element.destroy();
element.render();
Router.navigate(["/home"]);  // Angular-style
component.props.title;       // React-style
```

**Rule:** If an API name is not in the TypeComposer reference files or visible in the source, state the uncertainty rather than generating potentially incorrect code.
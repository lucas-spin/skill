# Reactivity Patterns

Reference: `src/core/ref/` — verified against source.

---

## Overview

TypeComposer's reactivity system is built around **`ref()`** — a smart factory function that returns a typed reactive container based on the initial value type.

```ts
import { ref } from "typecomposer";

const name   = ref("Alice");    // → RefString
const count  = ref(0);          // → RefNumber
const active = ref(false);      // → RefBoolean
const tags   = ref(["a", "b"]); // → RefList<string>
const meta   = ref({ x: 1 });   // → RefObject<{ x: number }>
```

The `DynamicRef<T>` type selects the correct class automatically.

---

## ref() — auto-typed factory

```ts
import { ref, type DynamicRef } from "typecomposer";

const score: DynamicRef<number> = ref(42); // RefNumber at runtime
score.update(100);
score.update(n => n + 1);
console.log(score.valueOf()); // 101
```

---

## RefString

```ts
import { ref, RefString } from "typecomposer";

const title = ref("Hello"); // RefString

// Subscribe (immediately emits current value)
title.subscribe((value) => console.log("title changed:", value));

// Listen (future changes only)
title.listen((value) => console.log("future:", value));

// Update
title.update("World");
title.update(s => s.toUpperCase());

// Bind to an element property
const span = new SpanElement();
title.subscribe(span, "text"); // span.text tracks title automatically
```

---

## RefNumber

```ts
import { ref } from "typecomposer";

const count = ref(0); // RefNumber
count.update(5);
count.update(n => n + 1);
count.subscribe((value) => console.log(value));
```

---

## RefBoolean

```ts
import { ref } from "typecomposer";

const visible = ref(false); // RefBoolean
visible.update(true);
visible.subscribe((v) => console.log("visible:", v));
```

---

## RefList

```ts
import { ref, RefList } from "typecomposer";

const items: RefList<string> = ref(["a", "b", "c"]);

// Mutation methods (all trigger subscribers)
items.push("d");
items.splice(1, 1);
items.update(["x", "y"]);

items.subscribe((list) => console.log("list updated:", list));
```

---

## RefMap

```ts
import { ref, RefMap } from "typecomposer";

const map: RefMap<string, number> = ref(new Map([["a", 1]]));
map.set("b", 2);
map.delete("a");
map.subscribe((m) => console.log(m));
```

---

## RefSet

```ts
import { ref, RefSet } from "typecomposer";

const set: RefSet<string> = ref(new Set(["x", "y"]));
set.add("z");
set.delete("x");
```

---

## RefState — finite state machine helper

```ts
import { RefState } from "typecomposer";

const status = new RefState<"idle" | "loading" | "done">("idle");
status.subscribe((s) => console.log("state:", s));
status.update("loading");
status.update("done");
```

---

## Computed — derived reactive values

`Computed` derives a value from one or more refs and re-evaluates when any dependency changes.

```ts
import { ref, Computed } from "typecomposer";

const firstName = ref("Jane");
const lastName  = ref("Doe");

const fullName = new Computed(
  [firstName, lastName],
  (f, l) => `${f} ${l}`
);

fullName.subscribe((name) => console.log("full name:", name));
// Immediately logs: "Jane Doe"

firstName.update("John");
// Logs: "John Doe"
```

> Verify `Computed` constructor signature — source: `src/core/ref/Computed.ts`.

---

## Global Ref registry

`Ref` provides a global registry for named refs (useful for cross-component communication):

```ts
import { ref, Ref } from "typecomposer";

// Register with a key
const myRef = ref("hello");
Ref.set("greeting", myRef);

// Retrieve anywhere
const greeting = Ref.get<string>("greeting");
greeting?.subscribe((v) => console.log(v));

// React when a named ref is first created
Ref.onCreated("greeting", (r) => console.log("greeting ref ready", r));
```

---

## Subscribing to element properties

The most idiomatic pattern to bind a ref to a DOM element property:

```ts
const count = ref(0);
const label = new SpanElement({ text: "0" });

// Bind: whenever count changes, label.text is updated automatically
count.subscribe(label, "text");
```

---

## Unsubscribing

```ts
const handler = (value: number) => console.log(value);
count.subscribe(handler);

// Later:
count.unsubscribe(handler);

// Unsubscribe all refs bound to an object (e.g. on component destroy)
import { Ref } from "typecomposer";
Ref.unsubscribeAll(myComponent);
```

---

## refObject — object ref without deep observation

For objects where you want reactive updates but **not** deep proxy observation of nested properties:

```ts
import { refObject } from "typecomposer";

const config = refObject({ theme: "dark", lang: "en" });
config.update({ theme: "light", lang: "fr" });
config.subscribe((v) => console.log(v));
```

---

## Naming conventions

| Type | Creation | Typed import |
|---|---|---|
| string | `ref("hello")` | `RefString` |
| number | `ref(0)` | `RefNumber` |
| boolean | `ref(false)` | `RefBoolean` |
| array | `ref([])` | `RefList<T>` |
| Map | `ref(new Map())` | `RefMap<K,V>` |
| Set | `ref(new Set())` | `RefSet<T>` |
| plain object | `ref({})` | `RefObject<T>` |
| plain object (no deep obs.) | `refObject({})` | `RefObject<T>` |
| finite states | `new RefState("idle")` | `RefState<T>` |
| derived | `new Computed([...], fn)` | `Computed<T>` |
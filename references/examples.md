# Examples

Full worked TypeComposer examples, grounded in verified APIs.

---

## 1. Counter

A reactive counter page demonstrating `ref()`, `subscribe`, and event handlers.

```ts
// src/pages/CounterPage.ts
import {
  App, BorderPanel, VBox, HBox,
  ButtonElement, H1Element, SpanElement,
  ref
} from "typecomposer";

export class CounterPage extends BorderPanel {
  onInit(): void {
    const count = ref(0); // RefNumber

    const display = new SpanElement({
      text: "0",
      fontSize: "3rem",
      fontWeight: "bold",
    });
    count.subscribe(display, "text");

    const decBtn = new ButtonElement({ text: "−", width: "48px", height: "48px" });
    const incBtn = new ButtonElement({ text: "+", width: "48px", height: "48px" });

    decBtn.onclick = () => count.update(n => n - 1);
    incBtn.onclick = () => count.update(n => n + 1);

    const controls = new HBox({ gap: "16px", alignItems: "center" });
    controls.append(decBtn, display, incBtn);

    const vbox = new VBox({
      gap: "24px",
      alignItems: "center",
      justifyContent: "center",
      height: "100vh",
    });
    vbox.append(new H1Element({ text: "Counter", textAlign: "center" }));
    vbox.append(controls);

    this.center = vbox;
  }
}

// src/main.ts
import { App } from "typecomposer";
import { CounterPage } from "./pages/CounterPage";

App.setPage(new CounterPage());
```

---

## 2. Todo list

Demonstrates `RefList`, `ForEach`, `TextField`, and list mutation.

```ts
// src/pages/TodoPage.ts
import {
  App, BorderPanel, VBox, HBox,
  ButtonElement, H1Element, SpanElement,
  TextField, ForEach,
  ref, type RefList
} from "typecomposer";

export class TodoPage extends BorderPanel {
  onInit(): void {
    const todos: RefList<string> = ref(["Buy groceries", "Walk the dog"]);

    // Input row
    const input  = new TextField({ placeholder: "New todo…", width: "240px" });
    const addBtn = new ButtonElement({ text: "Add", height: "36px" });

    addBtn.onclick = () => {
      const value = input.value?.trim();
      if (value) {
        todos.push(value);
        input.value = "";
      }
    };

    const inputRow = new HBox({ gap: "8px", alignItems: "center" });
    inputRow.append(input, addBtn);

    // Reactive list
    const list = new ForEach(todos, (item: string, index: number) => {
      const row = new HBox({ gap: "8px", alignItems: "center", padding: "4px 0" });
      row.append(new SpanElement({ text: item, flexGrow: "1" }));

      const delBtn = new ButtonElement({ text: "✕", width: "28px", height: "28px" });
      delBtn.onclick = () => todos.splice(index, 1);
      row.append(delBtn);
      return row;
    });

    const vbox = new VBox({
      gap: "16px",
      padding: "32px",
      maxWidth: "480px",
      margin: "40px auto",
    });
    vbox.append(new H1Element({ text: "Todo List" }));
    vbox.append(inputRow);
    vbox.append(list);

    this.center = vbox;
  }
}
```

---

## 3. Routed multi-page app

```ts
// src/pages/HomePage.ts
import { BorderPanel, VBox, H1Element, ButtonElement } from "typecomposer";
import { Router } from "typecomposer";

export class HomePage extends BorderPanel {
  onInit(): void {
    const vbox = new VBox({ gap: "16px", alignItems: "center", padding: "40px" });
    vbox.append(new H1Element({ text: "Home" }));

    const toAbout = new ButtonElement({ text: "Go to About" });
    toAbout.onclick = () => Router.go("/about");
    vbox.append(toAbout);

    this.center = vbox;
  }
}

// src/pages/AboutPage.ts
import { BorderPanel, VBox, H1Element, ButtonElement } from "typecomposer";
import { Router } from "typecomposer";

export class AboutPage extends BorderPanel {
  onInit(): void {
    const vbox = new VBox({ gap: "16px", alignItems: "center", padding: "40px" });
    vbox.append(new H1Element({ text: "About TypeComposer" }));

    const back = new ButtonElement({ text: "← Back" });
    back.onclick = () => Router.back();
    vbox.append(back);

    this.center = vbox;
  }
}

// src/main.ts
import { Router } from "typecomposer";
import { HomePage } from "./pages/HomePage";
import { AboutPage } from "./pages/AboutPage";

Router.create({
  routes: [
    { path: "/",      component: HomePage,  title: "Home" },
    { path: "/about", component: AboutPage, title: "About" },
  ],
  history: "history",
});
```

---

## 4. Nested routes with RouteView

```ts
// src/pages/DashboardShell.ts
import { BorderPanel, VBox, HBox, AnchorElement, RouteView } from "typecomposer";

export class DashboardShell extends BorderPanel {
  onInit(): void {
    const nav = new HBox({ gap: "16px", padding: "12px", backgroundColor: "#f0f0f0" });
    nav.append(new AnchorElement({ text: "Stats",   href: "/dashboard/stats" }));
    nav.append(new AnchorElement({ text: "Reports", href: "/dashboard/reports" }));

    this.top    = nav;
    this.center = new RouteView(); // child routes rendered here
  }
}

// src/main.ts
import { Router } from "typecomposer";
import { DashboardShell } from "./pages/DashboardShell";
import { StatsPage }      from "./pages/StatsPage";
import { ReportsPage }    from "./pages/ReportsPage";

Router.create({
  routes: [
    {
      path: "/dashboard",
      component: DashboardShell,
      children: [
        { path: "stats",   component: StatsPage },
        { path: "reports", component: ReportsPage },
      ],
    },
  ],
  history: "history",
});
```

---

## 5. Dependency injection — theme service

```ts
// src/services/ThemeService.ts
import { Service } from "typecomposer";
import { ref, type RefBoolean } from "typecomposer";

@Service
export class ThemeService {
  readonly dark: RefBoolean = ref(false);

  toggle(): void {
    this.dark.update(d => !d);
  }

  get isDark(): boolean {
    return this.dark.valueOf();
  }
}

// src/pages/SettingsPage.ts
import { App, BorderPanel, VBox, H1Element, ToggleButton, Inject } from "typecomposer";
import { ThemeService } from "../services/ThemeService";

export class SettingsPage extends BorderPanel {
  @Inject()
  private theme!: ThemeService;

  onInit(): void {
    const toggle = new ToggleButton({ text: "Dark mode" });
    toggle.onclick = () => this.theme.toggle();

    this.theme.dark.subscribe((isDark) => {
      document.body.classList.toggle("dark-theme", isDark);
    });

    const vbox = new VBox({ gap: "16px", padding: "32px" });
    vbox.append(new H1Element({ text: "Settings" }));
    vbox.append(toggle);

    this.center = vbox;
  }
}
```

---

## 6. Computed derived state

```ts
import { App, BorderPanel, VBox, SpanElement, ButtonElement, ref, Computed } from "typecomposer";

export class CartPage extends BorderPanel {
  onInit(): void {
    const price    = ref(29.99);   // RefNumber
    const quantity = ref(1);       // RefNumber

    const total = new Computed(
      [price, quantity],
      (p: number, q: number) => `$${(p * q).toFixed(2)}`
    );

    const totalLabel = new SpanElement({ text: "$29.99", fontSize: "1.5rem" });
    total.subscribe(totalLabel, "text");

    const incQty = new ButtonElement({ text: "+ qty" });
    incQty.onclick = () => quantity.update(n => n + 1);

    const vbox = new VBox({ gap: "12px", padding: "24px" });
    vbox.append(new SpanElement({ text: "Unit price: $29.99" }));
    vbox.append(incQty);
    vbox.append(totalLabel);

    this.center = vbox;
  }
}
```

---

## 7. Auth guard

```ts
// src/guards/AuthGuard.ts
import { Service } from "typecomposer";
import type { RouterGuard } from "typecomposer";

@Service
export class AuthGuard implements RouterGuard {
  beforeEach(response: {
    path: string;
    params: Record<string, any>;
    query: Record<string, any>;
    resolve: () => void;
    redirect: (path: string) => void;
    break: () => void;
    reject: () => void;
  }): void {
    const token = localStorage.getItem("auth_token");
    if (token) {
      response.resolve();
    } else {
      response.redirect("/login");
    }
  }
}

// Usage in route config
import { Router } from "typecomposer";
import { AuthGuard } from "./guards/AuthGuard";
import { DashboardShell } from "./pages/DashboardShell";

Router.create({
  routes: [
    { path: "/login",     component: LoginPage },
    { path: "/dashboard", component: DashboardShell, guard: AuthGuard },
  ],
  history: "history",
});
```

---

## 8. Global Ref registry for cross-component communication

```ts
import { ref, Ref } from "typecomposer";

// In a service or module initialisation
const currentUser = ref({ name: "Guest", role: "user" });
Ref.set("currentUser", currentUser);

// In any component
export class NavBar extends BorderPanel {
  onInit(): void {
    const userRef = Ref.get<{ name: string; role: string }>("currentUser");
    const label   = new SpanElement({ text: "Guest" });

    userRef?.subscribe((user) => {
      label.text = user.name;
    });

    this.center = label;
  }
}
```
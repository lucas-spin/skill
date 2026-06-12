# Routing Patterns

Reference: `src/core/router/` — verified against source (`Router.ts`, `RouteView.ts`, `RouterGuard.ts`).

---

## Overview

TypeComposer has a built-in `Router` class. It is a **singleton** — call `Router.create()` once, before any manual `App.setPage()`.
When the Router is active, it manages page rendering by calling `App.setPage()` internally.

---

## 1. Basic setup

```ts
import { Router } from "typecomposer";
import { HomePage } from "./pages/HomePage";
import { AboutPage } from "./pages/AboutPage";
import { NotFoundPage } from "./pages/NotFoundPage";

Router.create({
  routes: [
    { path: "/",      component: HomePage },
    { path: "/about", component: AboutPage },
  ],
  history: "history",           // "history" | "hash" | "memory" | "static" | "abstract"
  pageNotFound: NotFoundPage,   // optional custom 404 component
});
```

**Do NOT call `App.setPage()` manually when using the Router.**

---

## 2. `RoutePage` interface

```ts
interface RoutePage {
  path: string;
  component?: ComponentType | AsyncComponentLoader | ElementFactory;
  children?: RoutePage[];
  redirect?: string;
  title?: string;
  guard?: RouterGuard | RouterGuardType;
  extras?: {
    queryParamsHandling?: "merge" | "preserve" | "replace" | "";
    queryParams?: Record<string, any>;
  };
}
```

---

## 3. History modes

| Mode | Description |
|---|---|
| `"history"` | HTML5 `pushState` — clean URLs (default, requires server config) |
| `"hash"` | Hash-based URLs (`/#/path`) — works on static hosts |
| `"memory"` | In-memory routing — no URL bar changes |
| `"static"` | Static mode — for SSR/pre-render |
| `"abstract"` | Abstract — for non-browser environments |

---

## 4. Dynamic route parameters

Use `:paramName` in the path:

```ts
Router.create({
  routes: [
    { path: "/users",      component: UserListPage },
    { path: "/users/:id",  component: UserDetailPage },
  ],
  history: "history",
});
```

Access params inside a page component:

```ts
import { Router } from "typecomposer";

export class UserDetailPage extends BorderPanel {
  onInit(): void {
    const id = Router.params["id"];      // from :id segment
    const page = Router.params["page"];  // from ?page=2 query string
    // ...
  }
}
```

`Router.params` parses query-string values with type coercion (numbers, booleans, dates, JSON).

---

## 5. Programmatic navigation

```ts
import { Router } from "typecomposer";

// Navigate to a path
Router.go("/about");

// With query params
Router.go("/search", { queryParams: { q: "typecomposer", page: 1 } });

// With query-param merge strategy
Router.go("/search", {
  queryParams: { page: 2 },
  queryParamsHandling: "merge",
});

// Browser history
Router.back();
Router.forward();

// Force re-render of current route
Router.reload();
```

---

## 6. Nested routes with `RouteView`

For nested routing, use `RouteView` as the outlet in a parent component:

```ts
import { Router, RouteView, BorderPanel, HBox, AnchorElement } from "typecomposer";

export class DashboardPage extends BorderPanel {
  onInit(): void {
    const nav = new HBox({ gap: "12px" });
    const linkStats   = new AnchorElement({ text: "Stats",    href: "/dashboard/stats" });
    const linkReports = new AnchorElement({ text: "Reports",  href: "/dashboard/reports" });
    nav.append(linkStats, linkReports);

    this.top    = nav;
    this.center = new RouteView(); // child routes render here
  }
}

// Route config
Router.create({
  routes: [
    {
      path: "/dashboard",
      component: DashboardPage,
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

## 7. Redirects

```ts
{ path: "/old-path", redirect: "/new-path" }
```

---

## 8. Async (lazy) route components

```ts
Router.create({
  routes: [
    {
      path: "/heavy",
      component: () => import("./pages/HeavyPage"),
    },
  ],
  history: "history",
});
```

The default export of the dynamic import must be the page class.

---

## 9. Route guards

Implement `RouterGuard` to protect routes:

```ts
import { Service, RouterGuard } from "typecomposer";
import type { RouterGuardType } from "typecomposer";

@Service
export class AuthGuard implements RouterGuard {
  beforeEach(response: {
    path: string;
    params: Record<string, any>;
    query: Record<string, any>;
    redirect: (path: string) => void;
    resolve: () => void;
    break: () => void;
    reject: () => void;
  }): void {
    const isLoggedIn = !!localStorage.getItem("token");
    if (isLoggedIn) {
      response.resolve();
    } else {
      response.redirect("/login");
    }
  }
}

// Apply to a route
Router.create({
  routes: [
    { path: "/dashboard", component: DashboardPage, guard: AuthGuard },
  ],
  history: "history",
});
```

---

## 10. Useful Router statics

```ts
Router.pathname  // current pathname (without leading slash)
Router.props     // current route's params
Router.params    // query-string params (type-coerced)
Router.history   // current history mode
Router.resource  // reactive ref<object> for route resource data
```

---

## 11. Lifecycle hook: `beforeEach`

```ts
const router = Router.create({ routes: [...], history: "history" });
// Router.create returns void, but beforeEach is accessible via the instance pattern —
// verify the exact API for global hooks against current source.
```

> `beforeEach` is documented in `Router.ts` as a public instance property.
> Verify the exact API shape before relying on global navigation hooks.
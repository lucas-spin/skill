# Dependency Injection

Reference: `src/core/decorators/index.ts` — verified against source.

---

## Overview

TypeComposer provides a lightweight DI system via two decorators:
- `@Service` — marks a class as a singleton injectable service
- `@Inject` — injects a service into a component property

Both are imported from `"typecomposer"`.

---

## 1. Defining a service

Use `@Service` to register a class as a service. TypeComposer adds it to an internal service registry (`TypeComposer.injectServices`).

```ts
import { Service } from "typecomposer";

@Service
export class UserService {
  private users: string[] = ["Alice", "Bob"];

  getAll(): string[] {
    return [...this.users];
  }

  add(name: string): void {
    this.users.push(name);
  }
}
```

---

## 2. Injecting a service into a component

Use `@Inject()` on a property inside a component class. The default injection scope is `InjectedType.ROOT`.

```ts
import { BorderPanel, Inject, InjectedType } from "typecomposer";
import { UserService } from "./UserService";

export class UserListPage extends BorderPanel {
  @Inject()
  private userService!: UserService;

  onInit(): void {
    const users = this.userService.getAll();
    // build UI with users...
  }
}
```

---

## 3. Injection scopes (`InjectedType`)

```ts
import { Inject, InjectedType } from "typecomposer";

export class MyComponent extends BorderPanel {
  @Inject(InjectedType.ROOT)
  private rootService!: MyService;   // injects from root — default

  @Inject(InjectedType.SELF)
  private selfService!: MyService;   // injects from component itself

  @Inject(InjectedType.PARENT)
  private parentService!: MyService; // injects from parent component
}
```

| Scope | Description |
|---|---|
| `InjectedType.ROOT` (default) | Resolves from the root application context |
| `InjectedType.SELF` | Resolves from the current component's own context |
| `InjectedType.PARENT` | Resolves from the nearest parent component that provides the service |

---

## 4. Services in route guards

Route guards that are decorated with `@Service` are automatically resolved through the DI system:

```ts
import { Service, RouterGuard } from "typecomposer";
import { AuthService } from "./AuthService";

@Service
export class AuthGuard implements RouterGuard {
  @Inject()
  private authService!: AuthService;

  beforeEach(response: {
    path: string;
    resolve: () => void;
    redirect: (path: string) => void;
    break: () => void;
    reject: () => void;
    params: Record<string, any>;
    query: Record<string, any>;
  }): void {
    if (this.authService.isAuthenticated()) {
      response.resolve();
    } else {
      response.redirect("/login");
    }
  }
}
```

---

## 5. TypeComposer.inject (internal)

The Router source uses `TypeComposer.hasInject(guard)` and `TypeComposer.inject(guard, ...)` internally to resolve DI in guards. This is the framework's private injection bootstrap — you do not call this directly.

---

## 6. Best practices

- Mark **all** shared/singleton services with `@Service`
- Prefer `InjectedType.ROOT` (default) for app-wide services like `AuthService`, `UserService`, `ThemeService`
- Use `InjectedType.PARENT` for services that are scoped to a parent component tree
- Keep services **stateless or immutably-stateful** where possible; use `ref()` inside services for reactive state
- **Do not instantiate services with `new`** in components — let DI manage the lifecycle

---

## 7. Reactive services

Combine `@Service` with `ref()` for reactive, injectable state:

```ts
import { Service } from "typecomposer";
import { ref, RefBoolean } from "typecomposer";

@Service
export class ThemeService {
  readonly dark: RefBoolean = ref(false);

  toggle(): void {
    this.dark.update(d => !d);
  }
}

// In a component:
export class SettingsPage extends BorderPanel {
  @Inject()
  private theme!: ThemeService;

  onInit(): void {
    const toggle = new ToggleButton({ text: "Dark mode" });
    toggle.onclick = () => this.theme.toggle();

    this.theme.dark.subscribe((isDark) => {
      document.body.classList.toggle("dark", isDark);
    });

    this.center = toggle;
  }
}
```
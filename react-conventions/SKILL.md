---
name: react-conventions
description: >-
  Coding conventions for React + Vite + TypeScript projects by UFO Devs.
  Covers project folder structure, i18n with react-i18next, component
  architecture, form patterns with React Hook Form and Zod, and SCSS modules.
  Use when generating or reviewing code in any of these projects to ensure
  consistency with established patterns.
---

# React Conventions — UFO Devs

Reference conventions for all React projects: **events-portal-admin**,
**events-portal-web**, **totalizer-admin**, **ufo-pay-admin**.

---

## 1. Project Structure

```
src/
  App.tsx              # routes and layouts
  main.tsx             # entry point, mounts React, imports i18n config
  index.css            # @import ../public/styles/global.scss
  components/          # reusable UI components
  screens/             # pages organized by domain
  i18n/                # config.tsx, withTrans.tsx, es.json
  store/               # global state with Zustand
  types/               # TypeScript interfaces per domain
  utils/               # fetchService.ts, regex.ts, common.ts
  hooks/               # custom hooks
public/
  styles/              # global.scss, variables.scss, mixins.scss, index.scss
```

**Key rules:**
- No barrel `index.ts` re-export files. Import directly to the component folder (Vite resolves `index.tsx`).
- Screen folder names: **PascalCase**. Route paths: **kebab-case** (`/product-form`).
- Sub-sections of a screen go in an `elements/` subfolder.

---

## 2. i18n

**File structure:**

```
src/i18n/
  config.tsx      # i18next init
  withTrans.tsx   # HOC wrapping App with I18nextProvider
  es.json         # flat key-value translations (or en.json)
```

**config.tsx pattern:**

```tsx
import i18next from "i18next";
import { initReactI18next } from "react-i18next";
import * as es from "./es.json";

i18next.use(initReactI18next).init({
  lng: "es",
  resources: { es: { translation: es } },
  fallbackLng: "es",
  interpolation: { escapeValue: false },
  react: { useSuspense: false },
  keySeparator: false,   // keys are flat literals
  nsSeparator: false,
});

export default i18next;
```

**withTrans.tsx:**

```tsx
export function withTrans(WrappedComponent: React.ComponentType<Record<string, unknown>>) {
  return function WithTransComponent(props: Record<string, unknown>) {
    return <I18nextProvider i18n={i18next}><WrappedComponent {...props} /></I18nextProvider>;
  };
}
```

In `App.tsx`: `export default withTrans(memo(AppComponent));`

**Key conventions:**
- JSON is **flat** (no nesting). Keys in **snake_case**: `field_required`, `min_length`.
- Interpolation: `"min_length": "Minimum {{min}} characters"`.
- In components: `const { t } = useTranslation();` then `t("key")`.
- Outside React (Zod schemas): `import i18n from "i18next"; i18n.t("key")`.

**Zod error messages are i18n keys, translated in JSX:**

```ts
// form.ts
z.string().nonempty("field_required").email("email_invalid")
```

```tsx
// component
error={errors.email?.message ? t(errors.email.message) : undefined}
```

---

## 3. Components

**Folder pattern:**

```
src/components/ComponentName/
  index.tsx
  styles.module.scss
```

**Component template:**

```tsx
import styles from "./styles.module.scss";
import clsx from "clsx";

interface ComponentNameProps {
  label: string;
  error?: string;
  className?: string;
}

const ComponentName: React.FC<ComponentNameProps> = ({ label, error, className }) => {
  const { t } = useTranslation();
  return <div className={clsx(styles.container, className)}>{t(label)}</div>;
};

export default ComponentName;
```

**Export rules:**
- `export default` — base UI components (`GeneralInput`, `GeneralButton`, `MetricCard`).
- `export const` (named) — domain components and screens (`ProductCard`, `Login`).

**Icons:** always `@iconify/react` → `<Icon icon="mdi:check" width={20} height={20} />`.

---

## 4. Forms

**Stack:** `react-hook-form` + `zod` + `@hookform/resolvers/zod`

**file: `form.ts`** — always colocated with the screen or component:

```ts
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

export const buildFormSchema = () =>
  z.object({
    email: z.string().nonempty("field_required").email("email_invalid"),
    password: z.string().nonempty("field_required"),
  });

export type FormValues = z.infer<ReturnType<typeof buildFormSchema>>;

export function useLoginForm() {
  const form = useForm<FormValues>({
    resolver: zodResolver(buildFormSchema()),
    defaultValues: { email: "", password: "" },
    mode: "onChange",  // or "onBlur"
  });
  return { form };
}
```

Use `Controller` for custom inputs that don't support `register` directly.

---

## 5. SCSS Modules

**Global styles in `public/styles/`:**
- `global.scss` — CSS variables in `:root`, resets, fonts.
- `variables.scss` — SCSS variables mapping to `var(--)`.
- `mixins.scss` — `@mixin responsive($size)` with breakpoints: `xxxl`(1600) `xxl`(1400) `xl`(1200) `lg`(992) `md`(768) `sm`(576) `xs`(380).

**Per-component module:**

```scss
@use '../../../public/styles/variables' as variables;
@use '../../../public/styles/mixins' as mixins;

// If project has @styles alias:
// @use '@styles/variables.scss' as variables;

.container {
  color: var(--tundora);            // CSS token from :root
  font-family: variables.$font-karla; // SCSS var

  @include mixins.responsive(md) {
    padding: 0.5rem;
  }
}
```

**Conditional classes:** use `clsx`, never template strings.

---

## 6. TypeScript

**Types folder:**

```
src/types/
  store.ts       # one file per domain
  auth.ts
  events.ts
```

- Use `export interface` (not `type`) for API entities.
- Extend `Record<string, unknown>` for flexible API objects.
- Infer form types with `z.infer<ReturnType<typeof buildFormSchema>>`.

---

## 7. Stack Reference

| Package | Purpose |
|---------|---------|
| React 19 | UI |
| Vite 7 | Build |
| TypeScript 5.x | Types |
| react-router-dom 7 | Routing |
| react-hook-form | Forms |
| zod | Validation |
| zustand | Global state |
| axios | HTTP |
| i18next + react-i18next | i18n |
| sass | SCSS |
| clsx | Conditional classes |
| @iconify/react | Icons |
| recharts | Charts |

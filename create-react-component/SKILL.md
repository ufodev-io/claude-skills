---
name: create-react-component
description: >-
  Creates a new reusable React component following UFO Devs conventions:
  component folder with index.tsx, styles.module.scss, TypeScript props
  interface, i18n support via useTranslation, and SCSS modules using
  public/styles variables and mixins. Use when the user asks to create a
  component, input, card, button, modal, table, or any reusable UI element.
---

# Create React Component

Generates a new component following UFO Devs conventions.
For full pattern reference, see [react-conventions](../react-conventions/SKILL.md).

---

## Steps

1. Determine the component name (PascalCase) and its props.
2. Create `src/components/ComponentName/index.tsx`.
3. Create `src/components/ComponentName/styles.module.scss`.
4. Use `export default` for base UI; `export const` for domain components.

---

## index.tsx

```tsx
import styles from "./styles.module.scss";
import { useTranslation } from "react-i18next";
import clsx from "clsx";
import { Icon } from "@iconify/react";

interface ComponentNameProps {
  label: string;
  value?: string;
  error?: string;
  disabled?: boolean;
  className?: string;
  onChange?: (value: string) => void;
}

const ComponentName: React.FC<ComponentNameProps> = ({
  label,
  value,
  error,
  disabled = false,
  className,
  onChange,
}) => {
  const { t } = useTranslation();

  return (
    <div className={clsx(styles.container, { [styles.disabled]: disabled }, className)}>
      <label className={styles.label}>{t(label)}</label>
      {/* content */}
      {error && <span className={styles.error}>{error}</span>}
    </div>
  );
};

export default ComponentName;
```

---

## styles.module.scss

```scss
@use '../../../public/styles/variables' as variables;
@use '../../../public/styles/mixins' as mixins;

.container {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;

  @include mixins.responsive(sm) {
    width: 100%;
  }
}

.label {
  font-size: 0.875rem;
  font-family: variables.$font-karla;
  color: var(--tundora);
}

.error {
  font-size: 0.75rem;
  color: var(--red);
}

.disabled {
  opacity: 0.5;
  pointer-events: none;
}
```

> If the project uses the `@styles` alias (e.g. totalizer-admin), replace the `@use` path with `@use '@styles/variables.scss' as variables`.

---

## Checklist

- [ ] Props interface defined locally in the same file
- [ ] All visible text goes through `t("key")`, never hardcoded
- [ ] Error message displayed when `error` prop is present
- [ ] `clsx` used for conditional classes
- [ ] `@iconify/react` used for any icons
- [ ] New translation keys added to `src/i18n/es.json`

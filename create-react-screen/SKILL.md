---
name: create-react-screen
description: >-
  Creates a new React screen or page following UFO Devs conventions: screens
  folder with index.tsx, styles.module.scss, and an optional form.ts with
  React Hook Form and Zod validation. Registers the route in App.tsx. Use when
  the user asks to create a page, screen, view, route, or a new section of the
  app, with or without a form.
---

# Create React Screen

Generates a new screen following UFO Devs conventions.
For full pattern reference, see [react-conventions](../react-conventions/SKILL.md).

---

## Steps

1. Determine the screen name (PascalCase) and route (kebab-case).
2. Decide: does it need a form? **Yes → create `form.ts`**. No → skip it.
3. Create the files in `src/screens/ScreenName/`.
4. Register the route in `App.tsx`.
5. Add new translation keys to `src/i18n/es.json`.

---

## File structure

```
src/screens/ScreenName/
  index.tsx
  styles.module.scss
  form.ts            # only if the screen has a form
  elements/          # only if the screen has complex sub-sections
    SubSection/
      index.tsx
      styles.module.scss
```

---

## index.tsx — without form

```tsx
import styles from "./styles.module.scss";
import { useTranslation } from "react-i18next";

export const ScreenName = () => {
  const { t } = useTranslation();

  return (
    <div className={styles.container}>
      <h1 className={styles.title}>{t("screen_name_title")}</h1>
    </div>
  );
};
```

---

## index.tsx — with form

```tsx
import styles from "./styles.module.scss";
import { useTranslation } from "react-i18next";
import { useScreenNameForm, type FormValues } from "./form";
import { Controller } from "react-hook-form";

export const ScreenName = () => {
  const { t } = useTranslation();
  const { form } = useScreenNameForm();
  const { register, handleSubmit, control, formState: { errors } } = form;

  const onSubmit = async (values: FormValues) => {
    // API call here
  };

  return (
    <div className={styles.container}>
      <form onSubmit={handleSubmit(onSubmit)} className={styles.form}>
        <GeneralInput
          label={t("name")}
          error={errors.name?.message ? t(errors.name.message) : undefined}
          {...register("name")}
        />
        <GeneralButton type="submit">{t("save")}</GeneralButton>
      </form>
    </div>
  );
};
```

---

## form.ts

```ts
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

export const buildFormSchema = () =>
  z.object({
    name: z.string().nonempty("field_required"),
    // add fields here
  });

export type FormValues = z.infer<ReturnType<typeof buildFormSchema>>;

export function useScreenNameForm() {
  const form = useForm<FormValues>({
    resolver: zodResolver(buildFormSchema()),
    defaultValues: {
      name: "",
    },
    mode: "onBlur",
  });

  return { form };
}
```

---

## styles.module.scss

```scss
@use '../../../public/styles/variables' as variables;
@use '../../../public/styles/mixins' as mixins;

.container {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;

  @include mixins.responsive(md) {
    padding: 1rem;
  }
}

.title {
  font-size: 1.5rem;
  font-family: variables.$font-karla;
  color: var(--tundora);
}

.form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 40rem;
}
```

---

## Register route in App.tsx

```tsx
import { ScreenName } from "./screens/ScreenName";

// Inside <Routes>:
<Route path="/screen-name" element={<ScreenName />} />
```

---

## Checklist

- [ ] Screen exported as named export (`export const ScreenName`)
- [ ] Route path in kebab-case in App.tsx
- [ ] `form.ts` created if screen has a form
- [ ] Zod error messages are i18n keys; translated in JSX with `t(errors.field.message)`
- [ ] Complex sub-sections extracted to `elements/` subfolder
- [ ] New translation keys added to `src/i18n/es.json`

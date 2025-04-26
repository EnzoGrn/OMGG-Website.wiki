# 🌍 Internationalisation with next-intl

OMGG - Website uses [next-intl](https://next-intl.dev/) with the **Next.js 15** App Router to manage several languages. Currently, the supported languages are :
- 🇫🇷 French (`fr`)
- 🇬🇧 English (`en`)

***

## 📁 Project structure

```
messages/
  ├─ en.json
  └─ fr.json

src/
  ├─ app/
  │   └─ [locale]/
  │       ├─ layout.tsx
  │       └─ page.tsx
  ├─ i18n/
  │   ├─ navigation.ts
  |   ├─ routing.ts
  │   └─ request.ts
  └─ middleware.ts

next.config.ts
```

***

## ⚙️ Configuration

`next.config.ts`: Enables `next-intl` plugin in Next.js config
```ts
import type { NextConfig }  from "next";
import createNextIntlPlugin from "next-intl/plugin";

const withNextIntl = createNextIntlPlugin();

const nextConfig: NextConfig = {};

export default withNextIntl(nextConfig);
```

`middleware.ts`: Redirects or handles requests based on locale
```ts
import createMiddleware from "next-intl/middleware";

export default createMiddleware({
  locales: ["en", "fr"],
  defaultLocale: "en"
});

export const config = {
  matcher: ["/", "/(fr|en)/:path*"]
};
```

`request.ts`: Dynamically loads the correct translation file (e.g. `fr.json`)
```ts
import { hasLocale        } from 'next-intl';
import { getRequestConfig } from 'next-intl/server';
import { routing          } from './routing';

export default getRequestConfig(async ({ requestLocale }) => {
  const requested = await requestLocale;
  const locale = hasLocale(routing.locales, requested) ? requested : routing.defaultLocale;

  return {
    locale,
    messages: (await import(`../../messages/${locale}.json`)).default
  };
});
```

`routing.ts`: Locale definitions and default locale
```ts
import {defineRouting} from 'next-intl/routing';

export const routing = defineRouting({
  locales: ['en', 'fr'],
  defaultLocale: 'en'
});
```

`navigation.ts`: Custom hooks and helpers for localized `routing/navigation`
```ts
import { createNavigation } from 'next-intl/navigation';
import { routing          } from '@/i18n/routing';

export const {Link, getPathname, redirect, usePathname, useRouter} = createNavigation(routing);
```

***

## 📄 Layout & Pages

`layout.tsx`
```tsx
import { hasLocale, Locale, NextIntlClientProvider } from "next-intl";
import { getMessages, setRequestLocale             } from "next-intl/server";
import { notFound                                  } from "next/navigation";
import { routing                                   } from "@/i18n/routing";

import "@/app/globals.css";

export function generateStaticParams()
{
  return routing.locales.map((locale) => ({locale}));
}

export default async function RootLayout({ children, params }: Readonly<{ children: React.ReactNode, params: Promise<{locale: Locale}>}>) {
  const {locale} = await params;

  if (!hasLocale(routing.locales, locale))
    notFound();
  setRequestLocale(locale);

  let messages = {};

  try {
    messages = await getMessages({ locale });
  } catch (error) {
    notFound();
  }

  return (
    <html lang={locale}>
      <body>
        <NextIntlClientProvider>
          {children}
        </NextIntlClientProvider>
      </body>
    </html>
  );
}
```

`page.tsx`
```tsx
import { Locale, useTranslations } from "next-intl";
import { setRequestLocale        } from "next-intl/server";
import { use                     } from "react";
import Image                       from "next/image";

export default function Home({ params }: { params: Promise<{locale: Locale}> })
{
  const { locale } = use(params);

  setRequestLocale(locale);

  const t = useTranslations('NavbarLinks');

  return (
    <div>
      <h1>{t('portfolio')}</h1>
      <h1>{t('omgg')}</h1>
      <h1>{t('blog')</h1>
      <h1>{t('submit')}</h1>
    </div>
  );
}
```

***

## ➕ Add a new language

1. Add the translation file to the `messages/` folder, e.g. `es.json` for Spanish.
2. Update config in:
  - `src/middleware.ts`:
    - → locales: ["en", "fr", "es"]
    - → matcher: add the language `es` to the matcher.
  - `src/i18n/routing.ts` → add `es` in the list of locales.

(Optional) Create specific routes if needed in `app/[locale]/`.
Here the `[locale]` allows dynamic route creation with this template system.

***

## 🗣️ How to use translations in components

To use a portion of your translation file (e.g. `fr.json`), you can use the `useTranslations` hook provided by `next-intl`.

### 🧱 JSON structure

Let’s say your `fr.json` looks like this:
```json
{
  "NavbarLinks": {
    "portfolio": "Portfolio",
    "omgg": "OMGG",
    "blog": "Blog",
    "submit": "Soumettre un jeu"
  },
  "Home": {
    "title": "Bienvenue sur OMGG"
  }
}
```

You can access these values using `useTranslations`.

### ✅ Example: Accessing a section

```tsx
import { useTranslations } from "next-intl";

export default function Component() {
  const t = useTranslations('NavbarLinks');

  return (
    <nav>
      <ul>
        <li>{t('portfolio')}</li>
        <li>{t('omgg')}</li>
        <li>{t('blog')}</li>
        <li>{t('submit')}</li>
      </ul>
    </nav>
  );
}
```

This will look for `NavbarLinks.portfolio`, `NavbarLinks.omgg`, etc., in the `*.json` file for the current locale.

### 📌 Note

- If you call `useTranslations()` **without any argument**, you can access top-level keys directly:
```ts
const t = useTranslations();

t('Home.title'); // Accesses "Bienvenue sur OMGG"
```
- It's better to **scope translations by section** for maintainability.

***

<div align="center">
  <a href="./How-to-Set-Up-Your-VM-for-Development">⬅️ How to Set Up Your VM for Development</a> |
  <a href="./Components">Components ➡️</a>
</div>
# Strapi Integration

This section of the documentation provides explanations, context, and implementation details about the integration with the
[[OMGG – Backend](https://github.com/omgg-dev/omgg-backend)](https://github.com/omgg-dev/omgg-backend).

---

## 📦 Utilities (`src/components/Utils`)

### DynamicLoadIcon

`DynamicLoadIcon` allows Strapi editors to select icons using a simple slug rather than manually uploading assets.
The utility dynamically loads icons from libraries such as `react-icons` based on the slug provided.

Example:
A slug like `"fa6 FaGamepad"` will automatically load the corresponding icon from `react-icons/fa6`.

```tsx
import React from "react";
import * as Fa6 from "react-icons/fa6";
import * as Ri from "react-icons/ri";
import * as Si from "react-icons/si";
import { IconType } from "react-icons";

const libs: Record<string, any> = {
    "fa6": Fa6,
    "ri": Ri,
    "si": Si
}

export function DynamicLoadIcon(iconSlug: string) {
    // Split the string "Fa6 FaIcon" into ["Fa6", "FaIcon"]
    const array: string[] = iconSlug.split(' ');
    const lib = libs[array[0]];
    const Icon: IconType = (lib && array[1] && lib[array[1]]) ? lib[array[1]] : Fa6["FaQuestion"];
    
    return (
        <Icon className="size-6"/>
    );
}
```

---

### RenderText

`RenderText` allows Strapi users to define the text size (`H1`, `H2`, `H3`, or `P`) and whether the text is bold.
Optional class names can be applied, but styling should always be managed on the **frontend**, not inside Strapi.

```tsx
import { TextEnum } from "@/lib/enumerations/TextEnum";
import { TextProps } from "@/components/Section/Interface";
import { H1, H2, H3, P } from "@/components/Text/Text";

export function RenderText({ text, className }: { text: TextProps, className?: string })
{
    className = (text?.isBold) ? className += " font-bold" : className; 

    switch (text.size) {
        case TextEnum.H1:
            return (<H1 className={className}>{text.text}</H1>);
        case TextEnum.H2:
            return (<H2 className={className}>{text.text}</H2>);
        case TextEnum.H3:
            return (<H3 className={className}>{text.text}</H3>);
        default:
            return (<P className={className}>{text.text}</P>);
    }
}
```

---

## ⚙ Dynamic Component Factory

Located in:
`src/components/OMGG/Section/SectionLoader.tsx`

This factory enables Strapi users to manage dynamic zones with multiple interchangeable React components.
From a developer perspective, this approach avoids huge `switch` statements and makes dynamic rendering scalable.

```tsx
export function dynamicComponentFactory(dataBlocks: any) {

  return (
    <div>
      {dataBlocks.data.blocks.map((block: any, index: number) => {

        const Component = componentMap[block.__component];
        if (!Component) return null;

        const data = castBlockData(block, block.__component);
        if (!data) return null;

        return block.enableAnimation ? (
          <FadeInWhenVisible key={index}>
            {(dataBlocks.gameData && dataBlocks.gameData.data) ? (
              <Component data={data} additionalData={dataBlocks.gameData.data}/>
            ) : (
              <Component data={data}/>
            )}
          </FadeInWhenVisible>
        ) : (
          (dataBlocks.gameData && dataBlocks.gameData.data) ? (
            <Component data={data} additionalData={dataBlocks.gameData.data} key={index}/>
          ) : (
            <Component data={data} key={index}/>
          ) 
        );
      })}
    </div>
  );
}
```

---

## ➕ Adding New Dynamic Components

### Step 1 — Register in `componentMap`

To register a new component, simply add it to the map:

```tsx
const componentMap: Record<string, React.ComponentType<any>> = {
  "layout.hero-section":          OMGGHero,
  "layout.about":                 OMGGAbout,
  "layout.hero-trailer-section":  HeroTrailerSection,
  "layout.offers":                OMGGOffers,
  "layout.partners":              OMGGLogos,
  "layout.testimonials-section":  OMGGTestimonials,
  "layout.blog-section":          OMGGBlog,
  "layout.news-letter-form":      OMGGNewsLetter,
  "layout.media-gallery-section": MediaGallerySection,
  "layout.cta-section":           CTASection,
};
```

The key format is:

```
<component-category>.<component-name>
```

For example:

```
layout.about
layout.hero-section
```

---

### Step 2 — Describe Component Types

Although TypeScript is permissive, we keep a typing map for clarity:

```tsx
type ComponentTypeMap = {
  "layout.hero-section":             React.ComponentType<SectionProps<HeroProps>>;
  "layout.about":                    React.ComponentType<SectionProps<AboutProps, GameProps>>;
  "layout.hero-trailer-section":     React.ComponentType<SectionProps<HeroTrailerSectionProps, GameProps>>;
  "layout.offers":                   React.ComponentType<SectionProps<OffersProps>>;
  "layout.partners":                 React.ComponentType<SectionProps<PartnersProps>>;
  "layout.testimonials-section":     React.ComponentType<SectionProps<TestimonialsProps>>;
  "layout.blog-section":             React.ComponentType<SectionProps<BlogPostsProps>>;
  "layout.news-letter-form":         React.ComponentType<SectionProps<any>>;
  "layout.media-gallery-section":    React.ComponentType<SectionProps<GalleraySectionProps, GameProps>>;
  "layout.cta-section":              React.ComponentType<SectionProps<DownloadCTAProps, GameProps>>;
}
```

Each component receives:

1. **Main data returned from Strapi**
2. **Optional additional data (e.g., game information)**

Example `AboutProps`:

```tsx
export interface AboutProps {
  title:       TextProps;
  description: TextProps;
  text:        TextProps;

  callToAction?:  ButtonProps;

  logo: {
    url: string;
    alternativeText: string;
    className?: string;
  };

  className?: string; // Used in frontend, not in Strapi
}
```

---

### Step 3 — Adding Extra Data from Strapi

For example, `GameProps` describes additional game information:

```tsx
export interface GameProps {
  name: string;
  description: TextProps;
  slug: string;
  isNew: boolean;
  background: LogoProps;
  platforms: PlatformProps[];
  genrers: GenrerProps[];
  gallery: GalleryProps;
  download: DownloadProps;
  pngIllustration: LogoProps;
}
```

This data can then be attached to the page before rendering:

```tsx
export default async function Home({ params }: { params: Promise<{ slug: string; locale: Locale }> })
{
  const { slug, locale } = await params;
  
  setRequestLocale(locale);

  // Get page data with cache to avoid multiple fetches
  const gamePageData = await fetchDataSearchParams({ path: 'games-page', forceCache: false, locale: locale});

  // Fetch game details
  const gameDataRes = await fetchDataSearchParams({
    path:         'games/' + slug,
    forceCache:   false,
    locale:       locale
  });
  
  if (gameDataRes == undefined || gameDataRes?.data == null)
    return notFound();

  gamePageData.gameData = gameDataRes;

  return (
    <main className="w-full h-full overflow-hidden">
      {dynamicComponentFactory(gamePageData)}
    </main>
  );
}
```

---

## 📡 Fetching Data (`src/lib/strapi.ts`)

This file contains helpers to perform API requests to Strapi.
These may evolve over time, but are designed to standardize and simplify data fetching across the project.

---

## 📨 Sending Data Securely

If you need to **send data to Strapi**, do **not** make the request directly from the client-side React component.
This would expose secrets such as API tokens.

Instead, create a secure Next.js API route.

Example:
`src/app/api/news-letter-form/route.ts`

```tsx
import { NextRequest, NextResponse } from 'next/server';

const STRAPI_URL = process.env.NEXT_PUBLIC_STRAPI_URL || "http://localhost:1337";
const STRAPI_API_TOKEN = process.env.STRAPI_API_TOKEN;

const checkExisting = async (email: string, path: string) => {
    const url = new URL(`${STRAPI_URL}/api/${path}`);
    url.searchParams.set("filters[email][$eq]", email);
  
    const res = await fetch(url.toString(), { 
        method: 'GET',
        headers: {
            "Authorization": `Bearer ${STRAPI_API_TOKEN}`,
            "Content-Type": "application/json"
        }
    });
  
    const data = await res.json();
    return data.data.length > 0 ? data.data[0].documentId : null;
};

export async function POST(req: NextRequest)
{
    const body = await req.json();
    let url = new URL(`${STRAPI_URL}/api/${body.path}`);
    const existingDataId = await checkExisting(body.data.data.email, body.path);
    const headers: Record<string, string> = {
        "Content-Type": "application/json",
    };

    // TODO: create a token only for specific post route
    if (STRAPI_API_TOKEN) {
        headers["Authorization"] = `Bearer ${STRAPI_API_TOKEN}`;
    }

    let method = 'POST';

    if (existingDataId != null) {
        method = 'PUT';
        url = new URL(`${STRAPI_URL}/api/${body.path}/${existingDataId}`);
        url.searchParams.set("[id]", existingDataId);
    }

    const response = await fetch(url.toString(), {
        method: method,
        body: JSON.stringify(body.data),
        headers,
    })

     if (!response.ok) {
        return NextResponse.json({text: response.text}, {status: response.status});
    }

    return NextResponse.json({status: 200});
}
```

Using this pattern ensures:

✔ Sensitive tokens remain server-side
✔ No tokens are leaked to the browser
✔ Strapi receives properly authenticated write requests

---

## 🎉 Conclusion

This integration provides:

* A clean system for rendering dynamic Strapi blocks
* Strong developer ergonomics
* Secure ways to fetch and send data
* Easily scalable patterns for adding new frontend components, types, and data

Feel free to expand, optimize, and customize these utilities as your project grows.# Strapi Integration

This section of the documentation provides explanations, context, and implementation details about the integration with the
[[OMGG – Backend](https://github.com/omgg-dev/omgg-backend)](https://github.com/omgg-dev/omgg-backend).

---

## 📦 Utilities (`src/components/Utils`)

### DynamicLoadIcon

`DynamicLoadIcon` allows Strapi editors to select icons using a simple slug rather than manually uploading assets.
The utility dynamically loads icons from libraries such as `react-icons` based on the slug provided.

Example:
A slug like `"fa6 FaGamepad"` will automatically load the corresponding icon from `react-icons/fa6`.

```tsx
import React from "react";
import * as Fa6 from "react-icons/fa6";
import * as Ri from "react-icons/ri";
import * as Si from "react-icons/si";
import { IconType } from "react-icons";

const libs: Record<string, any> = {
    "fa6": Fa6,
    "ri": Ri,
    "si": Si
}

export function DynamicLoadIcon(iconSlug: string) {
    // Split the string "Fa6 FaIcon" into ["Fa6", "FaIcon"]
    const array: string[] = iconSlug.split(' ');
    const lib = libs[array[0]];
    const Icon: IconType = (lib && array[1] && lib[array[1]]) ? lib[array[1]] : Fa6["FaQuestion"];
    
    return (
        <Icon className="size-6"/>
    );
}
```

---

### RenderText

`RenderText` allows Strapi users to define the text size (`H1`, `H2`, `H3`, or `P`) and whether the text is bold.
Optional class names can be applied, but styling should always be managed on the **frontend**, not inside Strapi.

```tsx
import { TextEnum } from "@/lib/enumerations/TextEnum";
import { TextProps } from "@/components/Section/Interface";
import { H1, H2, H3, P } from "@/components/Text/Text";

export function RenderText({ text, className }: { text: TextProps, className?: string })
{
    className = (text?.isBold) ? className += " font-bold" : className; 

    switch (text.size) {
        case TextEnum.H1:
            return (<H1 className={className}>{text.text}</H1>);
        case TextEnum.H2:
            return (<H2 className={className}>{text.text}</H2>);
        case TextEnum.H3:
            return (<H3 className={className}>{text.text}</H3>);
        default:
            return (<P className={className}>{text.text}</P>);
    }
}
```

---

## ⚙ Dynamic Component Factory

Located in:
`src/components/OMGG/Section/SectionLoader.tsx`

This factory enables Strapi users to manage dynamic zones with multiple interchangeable React components.
From a developer perspective, this approach avoids huge `switch` statements and makes dynamic rendering scalable.

```tsx
export function dynamicComponentFactory(dataBlocks: any) {

  return (
    <div>
      {dataBlocks.data.blocks.map((block: any, index: number) => {

        const Component = componentMap[block.__component];
        if (!Component) return null;

        const data = castBlockData(block, block.__component);
        if (!data) return null;

        return block.enableAnimation ? (
          <FadeInWhenVisible key={index}>
            {(dataBlocks.gameData && dataBlocks.gameData.data) ? (
              <Component data={data} additionalData={dataBlocks.gameData.data}/>
            ) : (
              <Component data={data}/>
            )}
          </FadeInWhenVisible>
        ) : (
          (dataBlocks.gameData && dataBlocks.gameData.data) ? (
            <Component data={data} additionalData={dataBlocks.gameData.data} key={index}/>
          ) : (
            <Component data={data} key={index}/>
          ) 
        );
      })}
    </div>
  );
}
```

---

## ➕ Adding New Dynamic Components

### Step 1 — Register in `componentMap`

To register a new component, simply add it to the map:

```tsx
const componentMap: Record<string, React.ComponentType<any>> = {
  "layout.hero-section":          OMGGHero,
  "layout.about":                 OMGGAbout,
  "layout.hero-trailer-section":  HeroTrailerSection,
  "layout.offers":                OMGGOffers,
  "layout.partners":              OMGGLogos,
  "layout.testimonials-section":  OMGGTestimonials,
  "layout.blog-section":          OMGGBlog,
  "layout.news-letter-form":      OMGGNewsLetter,
  "layout.media-gallery-section": MediaGallerySection,
  "layout.cta-section":           CTASection,
};
```

The key format is:

```
<component-category>.<component-name>
```

For example:

```
layout.about
layout.hero-section
```

---

### Step 2 — Describe Component Types

Although TypeScript is permissive, we keep a typing map for clarity:

```tsx
type ComponentTypeMap = {
  "layout.hero-section":             React.ComponentType<SectionProps<HeroProps>>;
  "layout.about":                    React.ComponentType<SectionProps<AboutProps, GameProps>>;
  "layout.hero-trailer-section":     React.ComponentType<SectionProps<HeroTrailerSectionProps, GameProps>>;
  "layout.offers":                   React.ComponentType<SectionProps<OffersProps>>;
  "layout.partners":                 React.ComponentType<SectionProps<PartnersProps>>;
  "layout.testimonials-section":     React.ComponentType<SectionProps<TestimonialsProps>>;
  "layout.blog-section":             React.ComponentType<SectionProps<BlogPostsProps>>;
  "layout.news-letter-form":         React.ComponentType<SectionProps<any>>;
  "layout.media-gallery-section":    React.ComponentType<SectionProps<GalleraySectionProps, GameProps>>;
  "layout.cta-section":              React.ComponentType<SectionProps<DownloadCTAProps, GameProps>>;
}
```

Each component receives:

1. **Main data returned from Strapi**
2. **Optional additional data (e.g., game information)**

Example `AboutProps`:

```tsx
export interface AboutProps {
  title:       TextProps;
  description: TextProps;
  text:        TextProps;

  callToAction?:  ButtonProps;

  logo: {
    url: string;
    alternativeText: string;
    className?: string;
  };

  className?: string; // Used in frontend, not in Strapi
}
```

---

### Step 3 — Adding Extra Data from Strapi

For example, `GameProps` describes additional game information:

```tsx
export interface GameProps {
  name: string;
  description: TextProps;
  slug: string;
  isNew: boolean;
  background: LogoProps;
  platforms: PlatformProps[];
  genrers: GenrerProps[];
  gallery: GalleryProps;
  download: DownloadProps;
  pngIllustration: LogoProps;
}
```

This data can then be attached to the page before rendering:

```tsx
export default async function Home({ params }: { params: Promise<{ slug: string; locale: Locale }> })
{
  const { slug, locale } = await params;
  
  setRequestLocale(locale);

  // Get page data with cache to avoid multiple fetches
  const gamePageData = await fetchDataSearchParams({ path: 'games-page', forceCache: false, locale: locale});

  // Fetch game details
  const gameDataRes = await fetchDataSearchParams({
    path:         'games/' + slug,
    forceCache:   false,
    locale:       locale
  });
  
  if (gameDataRes == undefined || gameDataRes?.data == null)
    return notFound();

  gamePageData.gameData = gameDataRes;

  return (
    <main className="w-full h-full overflow-hidden">
      {dynamicComponentFactory(gamePageData)}
    </main>
  );
}
```

---

## 📡 Fetching Data (`src/lib/strapi.ts`)

This file contains helpers to perform API requests to Strapi.
These may evolve over time, but are designed to standardize and simplify data fetching across the project.

---

## 📨 Sending Data Securely

If you need to **send data to Strapi**, do **not** make the request directly from the client-side React component.
This would expose secrets such as API tokens.

Instead, create a secure Next.js API route.

Example:
`src/app/api/news-letter-form/route.ts`

```tsx
import { NextRequest, NextResponse } from 'next/server';

const STRAPI_URL = process.env.NEXT_PUBLIC_STRAPI_URL || "http://localhost:1337";
const STRAPI_API_TOKEN = process.env.STRAPI_API_TOKEN;

const checkExisting = async (email: string, path: string) => {
    const url = new URL(`${STRAPI_URL}/api/${path}`);
    url.searchParams.set("filters[email][$eq]", email);
  
    const res = await fetch(url.toString(), { 
        method: 'GET',
        headers: {
            "Authorization": `Bearer ${STRAPI_API_TOKEN}`,
            "Content-Type": "application/json"
        }
    });
  
    const data = await res.json();
    return data.data.length > 0 ? data.data[0].documentId : null;
};

export async function POST(req: NextRequest)
{
    const body = await req.json();
    let url = new URL(`${STRAPI_URL}/api/${body.path}`);
    const existingDataId = await checkExisting(body.data.data.email, body.path);
    const headers: Record<string, string> = {
        "Content-Type": "application/json",
    };

    // TODO: create a token only for specific post route
    if (STRAPI_API_TOKEN) {
        headers["Authorization"] = `Bearer ${STRAPI_API_TOKEN}`;
    }

    let method = 'POST';

    if (existingDataId != null) {
        method = 'PUT';
        url = new URL(`${STRAPI_URL}/api/${body.path}/${existingDataId}`);
        url.searchParams.set("[id]", existingDataId);
    }

    const response = await fetch(url.toString(), {
        method: method,
        body: JSON.stringify(body.data),
        headers,
    })

     if (!response.ok) {
        return NextResponse.json({text: response.text}, {status: response.status});
    }

    return NextResponse.json({status: 200});
}
```

Using this pattern ensures:

✔ Sensitive tokens remain server-side
✔ No tokens are leaked to the browser
✔ Strapi receives properly authenticated write requests

---

## 🎉 Conclusion

This integration provides:

* A clean system for rendering dynamic Strapi blocks
* Strong developer ergonomics
* Secure ways to fetch and send data
* Easily scalable patterns for adding new frontend components, types, and data

Feel free to expand, optimize, and customize these utilities as your project grows.
# 🧩 Components

This section of the documentation contains reusable components used throughout the OMGG website. Each component is designed to be modular, customizable, and internationalization-ready.

## 📁 Components structure

```
components/
  ├─ OMGG/
  ├─ Animator/
  ├─ [components]
  └─ ui/
```

- `OMGG/` refers to the OMGG site-specific component and its constants. (i.e. there is a navbar component, and in `OMGG/` we will store a modified version of this navbar for OMGG).
- `Animator` refers to the component using animation via [framer-motion](https://motion.dev/docs/react-motion-component).
- `[components]` refers to all folders and components on the site. (**Important!** there is no [components] folder, it's a name to specify all the other folders in the architecture).
- `ui/` refers to the download component of [shadcn](https://ui.shadcn.com/docs).

## 📌 Purpose

You’ll find explanations here for how to use core interface components, such as the Navbar, Buttons, Accordions, and more. We’ll guide you through how to configure them using the props and interfaces provided in the project.

### 🎨 1. [Shadcn](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#-1-shadcn-1)

UI components directly sourced from [shadcn/ui](https://ui.shadcn.com/docs), used for building accessible and well-designed interfaces.
All components are found in the `ui/` folder.
Can be customized using Tailwind CSS.

Examples: _Button_, _Input_, _Tooltip_, _Dialog_, _Accordion_, _etc_.

### 🧩 2. [OMGG](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#-2-omgg-1)

Custom and project-specific components for the OMGG platform.
Found in the `OMGG/` folder.
Often extend or modify components from other folders (e.g., custom `Navbar` version).
Include logos, branding blocks, or logic-tied components.

Sub-sections include:
- [🌐 OMGGNavbar](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#omggnavbar-component) - A top-of-page menu with all OMGG's navigable pages.
- [🧱 OMGGFooter](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#omggfooter-component) - A bottom-of-page menu with all OMGG's navigable pages.

### 🚀 3. [Animator](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#-3-animator-1)

Animated components built with [Framer Motion](https://motion.dev/docs/react-motion-component).
Found in the `Animator/` folder.
Include animation utilities and reusable motion-enhanced components.

Sub-sections include:
- [🎞️ FadeIn](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#fadeinwhenvisible-component) — An appearance animation.

### 🧱 4. [Components](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#-4-components-1)

Reusable components used across the OMGG site.

Sub-sections include:
- [🌐 Navbar](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#navbar-component) — A top-of-page menu with optional CTA button.
- [🦸‍♂️ Hero](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#hero-component) — A featured section to highlight your brand message.
- [💬 Testimonial](https://github.com/EnzoGrn/OMGG-Website/wiki/Components/#testimonial-component) — Showcasing user or partner quotes.

***

# 🎨 1. Shadcn

**Shadcn UI** is an open-source React component library built on **Radix UI** and styled with **Tailwind CSS**. It is used in the OMGG project to create elegant, accessible and consistent interfaces quickly.

All the Shadcn components we use are stored in the `components/ui/` folder.

### 📚 Official documentation
For more information, advanced customisation and component updates:
👉 https://ui.shadcn.com/docs

### ⚙️ Use

Each component can be imported directly from the `components/ui/` folder. For example:

```tsx
import { Button } from "@/components/ui/button";
import { Dialog } from "@/components/ui/dialog";
```

Once imported, the component can be used in any part of the site, using the props provided in the [official documentation](https://ui.shadcn.com/docs).

### 🎨 Customisation

All components can be styled using **Tailwind CSS**. You can:
- Add your own utility classes (`className`)
- Extend components as required via composition or `class-variance-authority`

### 🧪 Available components

Here are a few components commonly used in the project:

| Component | Main use |
|-----------|----------|
| `Button` | Action buttons in the site |
| `Input` | Text input fields |
| `Tooltip` | Explanatory tooltips |
| `Dialog` | Modal popups |
| `Accordion` | Nested drop-down menus |
| `Separator` | Visual separators |
| `Switch` | Activatable switches |

> ℹ️ **All components can be extended, modified or combined with others to meet specific interface requirements.**

### 🧩 Simple example

```tsx
<Button className="bg-primary text-white hover:bg-primary/80">
  Submit
</Button>
```

### 📦 Add a new Shadcn component

You can follow the official procedure for adding a component from the Shadcn CLI:

```sh
npx shadcn-ui@latest add [component]
```

This will generate the file in `components/ui/` with the project's Tailwind theme already applied.

<div align="center">
  <a href="#">⬅️ Components</a> |
  <a href="#-2-omgg-1">OMGG ➡️</a>
</div>

# 🧩 2. OMGG

Custom and project-specific components designed specifically for the OMGG platform.
Found in the `components/OMGG/` folder.

They often extend or customize base components (like `Navbar`, `Footer`, etc.) to match OMGG's branding, layout requirements, or navigation structure.

<a name="omggnavbar-component" />

## 🌐 OMGGNavbar

A branded version of the `Navbar` component for OMGG, tailored with specific menu items, CTA button, and logo configuration.

![OMGG Navbar](https://github.com/user-attachments/assets/39661c8b-db1d-4eb9-a64d-16a4edff6493)

### 🧩 Key Features:

- Pre-filled `menu`, `submit`, and `logo` props for easy import and use across the platform.
- Can be reused in all public-facing pages to ensure consistent branding.

```ts
import { OMGGNavbar } from "@/components/OMGG/navbar";
```

```tsx
<OMGGNavbar />
```

### 📦 What's inside:

- `OMGGNavbarValues` (constants) used as default props.
- Dynamic support for translations (via `next-intl`).
- Mobile-friendly and accessible.

<div align="center">
  <a href="#-1-shadcn-1">⬅️ Shadcn</a> |
  <a href="#omggfooter-component">OMGG Footer ➡️</a>
</div>

<a name="omggfooter-component" />

## 🧱 OMGGFooter

A custom Footer component for OMGG pages, aligned with brand identity and color scheme.

![OMGG Footer](https://github.com/user-attachments/assets/91ccd045-2428-42ec-8911-0ec9bc6b49a0)

### 🧩 Key Features:

- Contains site-wide footer links (e.g. Privacy, Terms, Contact).
- Easy to update and localize using shared config files.

```ts
import { OMGGFooter } from "@/components/OMGG/footer";
```

```tsx
<OMGGFooter />
```

### 📦 What's inside:

- `OMGGFooterValues` (constants) for all labels and links.
- Built to match the tone and style of the rest of the site.

> ℹ️ *Both components are optimized for internationalization (next-intl) and reusability, and are meant to be used only on OMGG-specific pages.*

<div align="center">
  <a href="#omggnavbar-component">⬅️ OMGG Navbar</a> |
  <a href="#-3-animator-1">Animator ➡️</a>
</div>

# 🚀 3. Animator

<a name="fadeinwhenvisible-component" />

## 🎞️ `FadeInWhenVisible` - Appearance animation

This component adds a fluid animation (fade + slide up) to any React element when it enters the user's field of vision.

> 💡 Based on `framer-motion` and `react-intersection-observer`.

### ✅ Use

```tsx
<FadeInWhenVisible>
  <div className="size-24 bg-red-500" />
</FadeInWhenVisible>
```

The child element (`<div />` here) will be animated once when it becomes visible at 20% in the viewport (`threshold: 0.2`), with a "fade + slide up" type animation.

### ⚙️ Props

| Name | Type | By default | Description |
|------|------|------------|-------------|
| `children` | `React.ReactNode` | - | Content to be animated. Can be a component or a JSX block. |
| `delay` | `number` | `0` | Delay (in seconds) before the animation starts. |

### 📦 Internal operation

- **Intersection Observer** (`useInView`): observes the entry into the viewport.
- **Animation** (`useAnimation`): controls the initial state (`opacity: 0, y: 30`) to a visible state (`opacity: 1, y: 0`).
- The animation is **played only once** using `triggerOnce: true`.

### 🧪 Example with delay

```tsx
<FadeInWhenVisible delay={0.3}>
  <div className="size-24 bg-red-500" />
</FadeInWhenVisible>
```

This adds a 0.3s delay to the animation. Ideal for **linking several elements together to create a waterfall effect**.

<div align="center">
  <a href="#omggfooter-component">⬅️ OMGG Footer</a> |
  <a href="#-4-components-1">Components ➡️</a>
</div>

# 🧱 4. Components

<a name="navbar-component" />

## 🌐 Navbar Component

The Navbar is a key component at the top of every page. It provides branding (via a logo), a structured menu, and optionally, a submit button for featured actions.

### 📸 Preview

![Navbar computer preview](https://github.com/user-attachments/assets/39661c8b-db1d-4eb9-a64d-16a4edff6493)
![Navbar phone preview](https://github.com/user-attachments/assets/487c4b28-2630-4cca-883f-17e46de71be1)

### ⚙️ Setup

The Navbar component is configured via the `NavbarProps` interface, which includes three main elements:

```ts
export interface NavbarProps {
  logo?: LogoProps;
  menu?: MenuItem[];
  submit?: {
    title: string;
    url: string;
  };
}
```

Let’s break this down:
- `logo`: An object with the image `src`, the `alt` text, and the `url` to redirect to on clicking.
- `menu`: An array of menu items, with optional nested dropdowns (accordions).
- `submit`: An optional call-to-action button with a title and destination URL.

### 🧱 Logo Configuration

```ts
export interface LogoProps {
  url: string;
  src: string;
  alt: string;
}
```

**Example:**

```ts
const logo = {
  url: "/",
  src: "./OMGG/Logo/Logo_SideText_Big.svg",
  alt: "OMGG Logo"
};
```

![OMGG Logo](https://github.com/user-attachments/assets/73855895-152e-4852-b1a7-fc3944eaa61e)

### 📋 Menu Configuration

```ts
export interface MenuItem {
  title: string;
  url: string;
  description?: string;
  icon?: React.ReactNode;
  items?: MenuItem[];
}
```

The menu can support dropdowns (accordion-style). Each `MenuItem` can optionally include:
- `description`: for extra context (on Accordion & NavigationMenuContent)
- `icon`: a visual element (on Accordion & NavigationMenuContent)
- `items`: nested submenus (on Accordion & NavigationMenuContent)

**Example:**

```ts
const menu = [{
  title: "OMGG",
  url: "/",
  items: [{
    title: "Careers",
    description: "Discover our job offers and join us",
    icon: <Sunset className="size-5 shrink-0" />,
    url: "/careers",
  }
]}];
```

<p float="left>
  <img src="https://github.com/user-attachments/assets/1dfe0d04-e040-4cc7-93e9-58e09d4da7f9" width="300" />

  <img src="https://github.com/user-attachments/assets/d2cea136-33d0-4f28-9176-f73a29702270" width="300" />
</p>

### ✅ Submit Button

The optional submit button is defined like so:

```ts
const submit = {
  title: "Submit a Game",
  url: "/submit"
};
```

It usually appears on the right side of the Navbar (_Computer view_) or on the bottom of the navbar (_Mobile & Tablet view_) and can be used to encourage user action.

### 🧪 Rendering the Navbar

To render the Navbar, simply use the provided data and component:

```tsx
<Navbar logo={logo} menu={menu} submit={submit} />
```

<div align="center">
  <a href="./Internationalization">⬅️ Internationalization</a> |
  <a href="#hero-component">Hero Component ➡️</a>
</div>

***

<a name="hero-component" />

## 🦸‍♂️ Hero Component

The Hero is a key component for your homepage or landing sections. It highlights your main message with a strong heading, a short description, actionable buttons, and a central illustration or image.
But it can also be used, for a big section with on the left some text and on the right some illustration.

### 📸 Preview

![Hero computer preview](https://github.com/user-attachments/assets/6ca46a09-56b1-47b4-b068-3700cfb24bc9)
![Hero tablet preview](https://github.com/user-attachments/assets/ae40841e-5df8-4478-ae3b-68dd17464717)

### ⚙️ Setup

The Hero component is configured via the `HeroProps` interface, which includes several key fields:

```ts
interface Text {
  text: string;
  size: TextEnum;
  className?: string;
};

export interface HeroProps {
  badge?: string;

  text: Text[];

  buttons?: {
    primary?: {
      text: string;
      url: string;
    };

    secondary?: {
      text: string;
      url: string;
    };
  };

  image: {
    src: string;
    alt: string;
    className?: string;
  };

  className?: string;
}
```

Let’s break this down:
- `badge`: *(optional)* a small label shown above the heading (e.g., "New", "Coming soon").
- `text`: List of all text (title, description...), of the Hero component.
- `buttons`: *(optional)* includes `primary` and/or `secondary` buttons with a `text` and a `url`.
- `image`: The visual element on the side — either a logo, illustration, or product image.
- `className`: For add more custom css rules to the Hero component.

---

### 🎯 Example Configuration

```ts
const hero: HeroProps = {
  badge: "Beta Access",

  text: [{
      text: "Level Up Your Game Night",
      size: TextEnum.H1, className: "my-6"
    },
    {
      text: "OMGG transforms board games into digital experiences, making them more accessible and connected than ever.",
      size: TextEnum.H2, className: "mb-6"
  }]

  buttons: {
    primary: {
      text: "Try It Now",
      url: "/signup"
    },
    secondary: {
      text: "How It Works",
      url: "/about"
    }
  },

  image: {
    src: "./OMGG/Logo/Logo_SideFullText_Big.svg",
    alt: "OMGG Full Logo",
    className: "max-h-96"
  }

  className: "bg-gradient-to-br from-[var(--primary)] to-[var(--detail)] min-h-[660px] lg:min-h-[690px]"
};
```

![Hero example preview](https://github.com/user-attachments/assets/db11d67f-8ab3-45f6-80b5-706aee75f38f)

---

### 🧪 Rendering the Hero

```tsx
<Hero badge={hero.badge} text={hero.text} image={hero.image} buttons={hero.buttons} className={hero.className} />
```

<div align="center">
  <a href="#navbar-component">⬅️ Navbar Component</a> |
  <a href="#navbar-component">Testimonial Component ➡️</a>
</div>

***

<a name="testimonial-component" />

## 💬 Testimonial Component

The **Testimonial** component is used to highlight quotes, reviews, or feedback from users or partners. It's perfect for building trust and showcasing social proof across the website.

### 📸 Preview

![image](https://github.com/user-attachments/assets/2c95fc90-e0b4-4439-a252-39e7a8d63e9d)

### ⚙️ Setup

The Testimonial component is rendered using a list of structured objects that follow the `TestimonialProps` format:

```ts
export interface TestimonialProps {
  id: string;
  text: string;
  name: string;
  role: string;
  avatar: string;
}
```

Let’s break it down:
- `id`: A unique identifier for each testimonial (used for keys).
- `text`: The actual testimonial content.
- `name`: The full name of the person.
- `role`: Their position and company.
- `avatar`: A profile image (URL string).

### 🎯 Example Configuration

```ts
const testimonials: TestimonialProps[] = [{
    id: "testimonial-1",
    text: "Lorem ipsum dolor sit amet consectetur adipisicing elit. Elig doloremque mollitia fugiat omnis! Porro facilis quo animi consequatur. Explicabo.",
    name: "Customer Name",
    role: "Position at Company",
    avatar: "https://shadcnblocks.com/images/block/avatar-1.webp",
  },
  {
    id: "testimonial-2",
    text: "Lorem ipsum dolor sit amet consectetur adipisicing elit. Elig doloremque mollitia fugiat omnis! Porro facilis quo animi consequatur. Explicabo.",
    name: "Customer Name",
    role: "Position at Company",
    avatar: "https://shadcnblocks.com/images/block/avatar-2.webp",
  },
  {
    id: "testimonial-3",
    text: "Lorem ipsum dolor sit amet consectetur adipisicing elit. Elig doloremque mollitia fugiat omnis! Porro facilis quo animi consequatur. Explicabo.",
    name: "Customer Name",
    role: "Position at Company",
    avatar: "https://shadcnblocks.com/images/block/avatar-3.webp",
}];
```

Know that this list can't be given to the `Testimonial` component like that, he need to be get by a **Provider** or an **api**.

### 🧪 Rendering the Testimonial

```tsx
<Testimonial />
```

<div align="center">
  <a href="#hero-component">⬅️ Hero Component</a>
</div>

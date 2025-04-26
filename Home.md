# 👋 Welcome to the OMGG - Website documentation

Welcome to the wiki of the [**OMGG - Website**](https://github.com/EnzoGrn/OMGG-Website) repository, the official website of the **OMGG** (One More Good Games) studio.

This repository contains the **entire front-end** of the main OMGG website. It is the studio's digital showcase and plays a central role in communicating and showcasing our work.

***

## 🧠 What is OMGG - Website?

The website aims to:
- 🎮 **Present the OMGG studio**: its history, ambitions and members.
- 🖼️ **Highlight its achievements**: a portfolio of past, current and future projects.
- 🤝 **Facilitate contact**: allow visitors to contact the team for partnerships, commercial proposals or collaborations.
- 📰 **Share the news**: keep the community informed about studio developments, updates and events.

***

## 🛠️ Technologies used in OMGG - Website

The development of the OMGG website is based on a set of modern technologies carefully selected to optimise performance, maintainability and user experience. Here is an overview of the main technologies used and the reasons for their choice:

### Frameworks and languages

- **Next.js**: This React framework offers a robust structure for developing high-performance web applications. Next.js facilitates server-side rendering (SSR) and static rendering (SSG), improving search engine optimisation (SEO) and page load times. It also provides efficient routing management and an enhanced developer experience thanks to its many built-in features.
- **TypeScript**: By adding static types to JavaScript, TypeScript enables errors to be detected at compile time, making the code easier to read. This facilitates code reviews and improves the long-term maintainability of the project.

### Styling and User Interface

- **Tailwind CSS**: This useful CSS framework speeds up the development process by allowing predefined classes to be applied directly to HTML. This reduces the need to write custom CSS, ensures design consistency and facilitates responsive development thanks to its classes dedicated to different screen sizes.
- **Shadcn UI**: This UI component library offers reusable, accessible and highly customisable elements. Unlike other libraries, Shadcn components are integrated directly into the project, giving you total control over their implementation. In addition, its modular nature ensures that the bundle is lightweight, as only the necessary components are included, optimising application performance.

By combining these technologies, [**OMGG - Website**](https://github.com/EnzoGrn/OMGG-Website) benefits from a solid foundation for delivering an optimal user experience while guaranteeing a clean and maintainable code architecture.

***

## 📊 Comparative study of UI libraries

| **Library** | **Shadcn UI** | **DaisyUI** | **Material UI (MUI)** |
|--------------|---------------|-------------|-----------------------|
| **Presentation** | Collection of reusable components integrated directly into the project, built with **Tailwind CSS** and **Radix UI**. | Component library based on **Tailwind CSS**, offering additional utility classes to speed up development. | Complete library of **React** components based on **Google's Material Design** principles. |
| **Benefits** | - **Total code control**: Components integrated directly into the source code, allowing complete customisation.<br>- **Accessibility**: Designed according to accessibility standards.<br>- **Lightweight**: Only the necessary components are included, optimising performance. | - **Easy to use**: Quick integration with Tailwind CSS thanks to ready-to-use components.<br>- **Customisation**: Easy customisation using **Tailwind CSS** utility classes. | - **Rich components**: Wide range of sophisticated and functional components.<br>- **Extensive community**: Large community and comprehensive documentation for easy support and learning. |
| **Disadvantages** | - **Manual integration**: Requires manual integration and maintenance of components, which can be time-consuming.<br>- **Young maturity**: Community and resources are still limited due to the newness of the project. | - **Dependency on Tailwind CSS**: Requires an understanding and use of Tailwind CSS, which can be an obstacle for some developers.<br>- **Less direct control**: Components not integrated directly into the source code, limiting advanced customisation. | - **Library weight**: Can significantly increase the size of the bundle due to its rich functionality.<br>- **Complex customisation**: Adapting components to specific needs can be complex due to predefined styles. |
| **Perfect for** | Projects requiring total control and extensive customisation of components. | Developers looking for rapid integration with **Tailwind CSS** and ready-to-use components. | Applications requiring a wide range of ready-to-use components and compliance with Material Design guidelines. |

## 📚 Sources

This comparison is based on official documentation and public analyses from specialist blogs and forums:

- [Shadcn UI Documentation](https://ui.shadcn.com/)
- [DaisyUI Documentation](https://daisyui.com/)
- [Material UI Documentation](https://mui.com/)
- Discussions and feedback on [Reddit](https://www.reddit.com/r/reactjs/) and [Stack Overflow](https://stackoverflow.com/)
- Personal experiments via Next.js + Tailwind projects

***

## 📘 Going further: Technical documentation

Now that you have a general overview of the OMGG - Website project, let's dive into the technical side.

In the next sections, you'll find in-depth documentation about how the website works under the hood, including:

- ✍️ [Github Normes](./Normes) - How the company's **Github** environment works.
- 🖥️ [How to Set Up Your VM for Development](./How-to-Set-Up-Your-VM-for-Development) - How to setup a vm for OMGG.
- 🌍 [Internationalization (i18n)](./Internationalization) – How we manage multiple languages with `next-intl` and how to add a new one
- 🧩 [Components](./Components) - How to use the website components

Each topic comes with clear examples, configuration snippets, and best practices used within the project.

<div align="center">
  <a href="./Normes">Normes ➡️</a>
</div>
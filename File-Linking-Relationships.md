In order to split code into logical blocks, the relationship structure between files is as follows.

> Files are indented with four spaces, configured to the tab key.

<details>
  <summary>
    <h3><em>Directory tree view</em></h3>
  </summary>

  ```
  /frontend
  │  /public                     → Static assets (images, fonts, icons, etc.)
  │  │   ├── favicon.ico         → App favicon
  │  │   ├── images/             → Global images used across the app
  │  │   ├── fonts/              → Custom fonts if not imported via Google Fonts
  │  │   └── uploads/            → User-uploaded or dynamically generated assets
  │  │
  │  /src                        → The core source code of the application
  │  │
  │  ├── /app/[lang]             → Next.js routes, layouts, and middleware
  │  │   ├── layout.js           → Root layout file (wraps the entire app)
  │  │   ├── page.js             → Main app entry point
  │  │   ├── api/                → API routes (server-side logic)
  │  │   └── ...                 → Additional app-related files
  │  │
  │  ├── /assets                 → Global styles, Tailwind entry, and other CSS/SCSS
  │  │   ├── tailwind.css        → Tailwind CSS initialization
  │  │   ├── global.scss         → Global styles for the app
  │  │   ├── theme.scss          → Light/dark mode styles
  │  │   ├── animations.scss     → Global animations
  │  │   └── ...                 → Any other static styles
  │  │
  │  ├── /components             → Reusable UI components (buttons, cards, modals, etc.)
  │  │   ├── blocks/             → Self-contained blocks of reusable UI
  │  │   ├── dialogs/            → Modals, popups, etc.
  │  │   ├── elements/           → Granular reusable UI elements
  │  │   ├── footers/            → Footer components
  │  │   └── navbars/            → Navigation-related components
  │  │
  │  ├── /config                 → Project-wide constants & environment settings
  │  │   ├── env.js              → Environment variables and base URLs
  │  │   ├── api.js              → API endpoints & configurations
  │  │   └── settings.js         → Global app settings (e.g., theme, language options)
  │  │
  │  ├── /hooks                  → Custom React hooks for state & side effects
  │  │   ├── useAuth.js          → Handles authentication state
  │  │   ├── useSectionScroll.js → Scroll-based navigation logic
  │  │   ├── useTheme.js         → Manages dark/light theme switching
  │  │   └── ...                 → Any other custom hooks
  │  │
  │  ├── /lib                    → External services, API wrappers, and DB connections
  │  │   ├── db.js               → Database connection setup (if applicable)
  │  │   ├── auth.js             → Authentication-related API calls
  │  │   ├── stripe.js           → Payment processing integration
  │  │   └── ...                 → Other third-party integrations
  │  │
  │  ├── /providers              → Context API providers (global state management)
  │  │   ├── AuthProvider.js     → Provides authentication context
  │  │   ├── ThemeProvider.js    → Manages global theme state
  │  │   ├── ContentProvider.js  → Centralized content management
  │  │   └── ...                 → Any other global providers
  │  │
  │  ├── /utils                  → General helper functions (non-React utilities)
  │  │   ├── /helpers            → [ADD DESCRIPTION]
  │  │   ├── /animations         → [ADD DESCRIPTION]
  │  │   ├── /manual             → Scripts used manually, not auto-managed
  │  │   │   ├── /custom         → Project-specific, ad hoc scripts
  │  │   │   └── /standalone     → Internal scoped scripts (not globally bundled)
  │  │   ├── formatDate.js       → Formats dates into readable formats
  │  │   ├── debounce.js         → Prevents excessive function calls
  │  │   ├── fetchData.js        → Simplifies API requests
  │  │   ├── domHelpers.js       → Functions for DOM manipulation
  │  │   └── ...                 → Other non-React utility functions
  │  │
  │  └── middleware.js           → Middleware logic for handling requests
  │
  ├── package.json               → Defines project dependencies and scripts
  ├── package.json               → Defines project dependencies and scripts
  ├── package.json               → Defines project dependencies and scripts
  ├── package.json               → Defines project dependencies and scripts
  └── package.json               → Defines project dependencies and scripts
  ```

  <br>
</details>


## JavaScript & JSX

All related files are stored in the `frontend` folder:
-   **Static assets**, such as favicon, fonts, videos, and external scripts that need to be accessible to the public at a fixed URL are placed in the `public` folder.
-   **Local files**, including pages, components, and styles, are kept within the [`src` folder](https://nextjs.org/docs/app/building-your-application/configuring/src-directory) (which is optional but common for organizing the source code).
> Next.js's [`<Image />`](https://nextjs.org/docs/app/api-reference/components/image) component is highly effective at optimizing images, so placing images in the `src` folder allows them to take advantage of automatic optimization (like lazy loading, resizing, and serving in modern formats like WebP), which isn't possible if they're in the public folder.

<details>
  <summary>
    <h3><em>External structure</em></h3>
  </summary>

  For best practice, use `.js` for pages and `.jsx` for components (*though both extensions are interchangeable*).<br>

  > <sub>The structure also supports `.ts` and `.tsx` versions out-of-the-box, as the router and aliases have been adapted for seamless use with both **JavaScript** and **TypeScript**.</sub>

  1.  [*Next.js*](https://nextjs.org/)'s [App Router](https://nextjs.org/docs/app) (available from version `13`) uses [`layout.js`](https://nextjs.org/docs/app/api-reference/file-conventions/layout) as its top-level entry point, meaning that it's where the shared UI is placed. It contains:
      1.  Fonts (applied to the `<html>` tag via CSS variables)

      2.  `HeadComponent.jsx` ([spreads](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax) `<head>` components into the [`metadata` object](https://nextjs.org/docs/app/api-reference/functions/generate-metadata#the-metadata-object))
          -   Favicon
          -   Scripts
          -   SEO
          -   Stylesheets

      3.  `RootLayout` component (used to define the `<html>` and `<body>` tags and other globally shared UI)

      4.  Outer wrapper classes:

              ```
              <body className="bg_color_white fx_load" />
                  <div className="container_humanbit_overflow scrollbar_spacing" id="page" />
                      <div className="container_humanbit_structure container-fluid" />
              ```

      5.  [`children`](https://nextjs.org/docs/app/api-reference/file-conventions/layout#children-required) (*required*) and [`params`](https://nextjs.org/docs/app/api-reference/file-conventions/layout#params-optional) (*optional*) props

  2.  `page.js` (routes to the website's home page)

  3.  `page.module.css`/`page.module.scss` (**Next.js**'s built-in **CSS**/**Sass** compiler)

      **Next.js** supports **Sass** Modules, which locally scope styles to components by compiling SCSS to CSS and dynamically injecting the styles into the page's `<style>` tag at runtime. This prevents style conflicts and optimizes CSS for both development (with hot reloading) and production (with minimized, tree-shaken styles). Global SCSS files are compiled into a separate CSS file in production.

      > <sub>Tree-shaking ensures that only the CSS used by the current page or component is loaded.</sub>

  4.  `globals.css`/`globals.scss`

  1.  folders: app, components, hooks, styles

  1.  src/public

  1.  routes/aliases, can use JS and TSX together out-of-the-box

  1.  The only way a script file can be diretly included in Next.js is when placed on the public folder.

  <br>
</details>

<details>
  <summary>
    <h3><em>Internal structure</em></h3>
  </summary>

  Just as most things in JavaScript are handled as objects (even primitives behave like objects when accessed via methods), in JSX, every element or include can be considered a component—including pages.<br>

  > An **object** is a collection of key-value pairs, where keys are strings (or symbols) and values can be any data type, including functions

  1.  [ES6 Module Exports](https://www.w3schools.com/js/js_es6.asp#mark_modules) [#](https://262.ecma-international.org/6.0/#sec-modules)
      -   Default Exports: <u>Pages</u> in **Next.js** *must* use <u>default exports</u>, as **Next.js** automatically looks for these in the `pages` or `app` directory to render components.

      -   Named Exports: For <u>components</u>, <u>named exports</u> are used for naming consistency across the project, although either type is allowed.

  2.  `return` statement
      -   `return ( ... );` is typically used when returning **JSX** *elements* (as in an **HTML-like** structure) within a component.
      -   `return { ... };` commonly used when returning an *object* from a function or method, possibly containing multiple key-value pairs.

  <br>
</details>

### **Global Provider – Quick Manual**  

#### **1️⃣ Create the Provider**  
- **Location:** `/providers/GlobalProvider.jsx`  
- **Purpose:** Stores **global state & shared API data**  
- **Includes:** `useState` for data, `createContext`, and `useContext`  

```jsx
"use client";
import { createContext, useContext, useState } from "react";

const GlobalContext = createContext();

export function GlobalProvider({ children }) {
  const [globalState, setGlobalState] = useState({});
  const [apiData, setApiData] = useState(null);

  return (
    <GlobalContext.Provider value={{ globalState, setGlobalState, apiData, setApiData }}>
      {children}
    </GlobalContext.Provider>
  );
}

export function useGlobalContext() {
  return useContext(GlobalContext);
}
```

---

#### **2️⃣ Add It to Root Layout**  
- **Location:** `/app/[lang]/layout.js`  
- **Wraps `<GlobalProvider>` around `children`**  

```jsx
import { GlobalProvider } from "@/providers/GlobalProvider";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <GlobalProvider>{children}</GlobalProvider>
      </body>
    </html>
  );
}
```

---

#### **3️⃣ Use It in Any Component**  
- **Import & call `useGlobalContext()`**  
- **Read & update state**  

```jsx
import { useGlobalContext } from "@/providers/GlobalProvider";

export default function MyComponent() {
  const { globalState, setGlobalState } = useGlobalContext();

  return <button onClick={() => setGlobalState({ clicked: true })}>Click</button>;
}
```

---

### **🔹 Summary**  
✅ **Store state & API data in `GlobalProvider.jsx`**  
✅ **Wrap the app in `GlobalProvider` (inside `layout.js`)**  
✅ **Access it anywhere with `useGlobalContext()`**  

Done. **No prop drilling, global state available anywhere.** 🚀

***

## Sass (SCSS)

All related files can be found within the `static` folder.

<details>
  <summary>
    <h3><em>External structure</em</h3>
  </summary>

  1.  A general upper-level entry point file ([`style.scss`](./blob/main/workspace/static/scss/style.scss)) calls (through the scoped loader [@use](https://sass-lang.com/documentation/at-rules/use/) rule) all mid-level controllers and acts as the sole compiling source.

  2.  Four mid-level controllers (*pages* [[`_partials.scss`](./blob/main/workspace/static/scss/controllers/_partials.scss)], *modules* [[`_extends.scss`](./blob/main/workspace/static/scss/controllers/_extends.scss)], [`_mixins.scss`](./blob/main/workspace/static/scss/controllers/_mixins.scss) and [`_variables.scss`](./blob/main/workspace/static/scss/controllers/_variables.scss) [the two latter combined into [`_dynamics.scss`](./blob/main/workspace/static/scss/controllers/_dynamics.scss)]) that [@forward](https://sass-lang.com/documentation/at-rules/forward/) all the single files to [`style.scss`](./blob/main/workspace/static/scss/style.scss) for compilation.

  3.  All the lower-level single files of each component type (*pages* [[partials](./blob/main/workspace/static/scss/partials)], *extends* [[modules](./blob/main/workspace/static/scss/modules)], [mixins](./blob/main/workspace/static/scss/mixins) and [`_variables.scss`](./blob/main/workspace/static/scss/controllers/_variables.scss)) in which the style is actually written.

  > <sub>**NOTE¹:** The scoped [@use](https://sass-lang.com/documentation/at-rules/use/) rule is encouraged by the [Sass team](https://sass-lang.com/) rather than the global [@import](https://sass-lang.com/documentation/at-rules/import/) rule that will soon be [deprecated](https://github.com/sass/sass/blob/main/accepted/module-system.md#timeline) due to its numerous conflicting issues.</sub><br>
  > <sub>**NOTE²:** Since they're part of the main page structure, [navigation bar](./blob/main/workspace/static/scss/partials/navbars), [footer](./blob/main/workspace/static/scss/partials/_footer.scss) and [general style](./blob/main/workspace/static/scss/partials/_general.scss) modules are placed within the pages *folder* ([partials](./blob/main/workspace/static/scss/partials)) and called on the pages *controller* ([`_partials.scss`](./blob/main/workspace/static/scss/controllers/_partials.scss)) even though they're [modular](./blob/main/workspace/static/scss/modules) components, for intuitive display.</sub>

  <br>
</details>

<details>
  <summary>
    <h3><em>Internal structure</em></h3>
  </summary>

  Different file types *must* call different controllers.<br>
  That is because since the [@use](https://sass-lang.com/documentation/at-rules/use/) rule is scoped, <u>it's fundamentally impossible</u> to globally relate all files to each other from a single high-level entry point as it would send them into a loop.<br>
  This was intended to avoid unexpected interactions, such as not being able to call mixins on a contained context.

  1.  [partials](./blob/main/workspace/static/scss/partials) files call the [`_extends.scss`](./blob/main/workspace/static/scss/controllers/_extends.scss) and [`_dynamics.scss`](./blob/main/workspace/static/scss/controllers/_dynamics.scss) controllers.

  2.  [modules](./blob/main/workspace/static/scss/modules) files call the [`_dynamics.scss`](./blob/main/workspace/static/scss/controllers/_dynamics.scss) controller.

  3.  [mixins](./blob/main/workspace/static/scss/mixins) files call the [`_variables.scss`](./blob/main/workspace/static/scss/controllers/_variables.scss) controller.

  <br>
</details>


## **Favicon Guide**

**Generate here:** [RealFaviconGenerator](https://realfavicongenerator.net/favicon-generator/nextjs)

### **Recommended Source Image**
- **Format:** **SVG (best) or PNG**
- **SVG** → Scales perfectly (**512x512px+** recommended)
- **PNG** → Use at least **512x512px** (**1024x1024px** preferred)
- **Proportions:** **Square (1:1 ratio)**
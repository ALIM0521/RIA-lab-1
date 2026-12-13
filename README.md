
# Lab 1 — Web Platform and RIA Architecture

## 1. Introduction

In this lab, I worked on the first part of the MboaChop Web application. The project focuses on presenting the menu of Chez Maman Suzanne using different web application architectures: Multi-Page Application (MPA), Single-Page Application (SPA), and Server-Side Rendering (SSR).

I also explored how web pages are loaded, rendered, and updated in the browser.

## 2. Objectives

The main objectives of this lab were to:

- Set up a web project using Node.js, npm, Vite, and TypeScript.
- Work with menu data and display prices in FCFA.
- Create a traditional HTML page and a client-rendered page.
- Implement a Server-Side Rendering example.
- Understand the Critical Rendering Path.
- Study JavaScript tasks, microtasks, and the event loop.
- Identify and improve long-running JavaScript tasks.
- Fetch data using HTTP requests.
- Inspect browser network requests.
- Implement accessible page controls.
- Compare MPA, SPA, and SSR architectures.
- Generate a production build.

## 3. Technologies and Tools

- HTML5
- CSS3
- JavaScript
- TypeScript
- Node.js
- npm
- Vite
- Vitest
- Browser Developer Tools

## 4. Project Structure

- `public/`: Contains static files, menu data, and stylesheets.
- `src/lib/`: Contains shared utilities and application logic.
- `src/menu/`: Contains menu rendering functions.
- `src/lab/`: Contains event-loop and performance experiments.
- `src/checkpoints/`: Contains the tests for the different lab steps.
- `scripts/`: Contains scripts used for server-side rendering.

## 5. Installation and Execution

To install the project dependencies:

```bash
npm install
```

To start the development server:

```bash
npm run dev
```

To run the tests:

```bash
npm test
```

To execute the SSR example:

```bash
npm run ssr
```

To generate the production build:

```bash
npm run build
```

## 6. Conclusion

This lab helped me understand the foundations of Rich Internet Applications. I gained practical experience with web application architectures, browser rendering, JavaScript execution, and performance optimization.

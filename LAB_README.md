# MboaChop Web — Lab 1

## Introduction

In this lab, I worked on a web project called MboaChop Web. The project is based on a food vendor named Chez Maman Suzanne.

The main purpose of this lab was to understand how web applications work and how the same website can be displayed using different approaches.

## What I Worked On

I developed and studied three ways of displaying the vendor's menu:

- **MPA (Multi-Page Application):** A menu displayed using a normal HTML page.
- **SPA (Single-Page Application):** A page where JavaScript and the DOM are used to display the content.
- **SSR (Server-Side Rendering):** A page generated as an HTML string on the server side.

I also worked on experiments related to the JavaScript event loop, long-running tasks and the critical rendering path.

These activities helped me understand how browsers process and display web pages.

## Technologies Used

- HTML
- CSS
- JavaScript and TypeScript
- Node.js
- npm
- Vite
- Vitest

## Project Structure

- `public/`: Contains the HTML page, CSS file and menu data.
- `src/lib/`: Contains the main utility functions, data types and menu loader.
- `src/menu/`: Contains the DOM and HTML rendering functions.
- `src/lab/`: Contains the event-loop and long-task experiments.
- `src/checkpoints/`: Contains the tests for the different steps.
- `scripts/ssr.ts`: Contains the server-side rendering script.
- `steps/`: Contains earlier versions of files used during the lab.
- `exercises/`: Contains the practical exercise solutions.
- `pitfalls/`: Contains examples of common mistakes and their tests.

## How to Run the Project

First, I install the project dependencies:

    npm install

To start the development server:

    npm run dev

To run the tests:

    npm test

To display the server-rendered page:

    npm run ssr

To build the project:

    npm run build

## Conclusion

Through this first lab, I learned the differences between MPA, SPA and SSR. I also improved my understanding of how the browser renders a page and how JavaScript handles different tasks.

This lab gave me the foundation for working on the next parts of the MboaChop Web project.

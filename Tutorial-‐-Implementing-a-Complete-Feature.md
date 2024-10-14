
After reading our [Project Overview](https://github.com/SCE-Development/spartan-compass/wiki/Project-Overview), you might still be confused about how all these pieces fit together. On this page, we're going to walk through implementing a new feature completely, from frontend to backend, using most parts of the stack.

Before starting this tutorial
- [ ] You've read through our [Project Overview](https://github.com/SCE-Development/spartan-compass/wiki/Project-Overview/)
- [ ] You've completed the [Dessert Problem](https://docs.google.com/document/d/1nMpUCihzsTXyMMUmo78Ow7qF211FAXp8hRd2fA04SwI/edit#heading=h.ozn6ffpbdybq) for Clark 
- this isn't mandatory, but I highly recommend doing this first since it has a more traditional setup with a completely separate frontend and backend, making it easier to understand the data flow; in SvelteKit, you hop between the frontend and backend code a lot since it's a metaframework
- [ ] The project is cloned and set up on your computer (see the "Getting Started" wiki [page](https://github.com/SCE-Development/spartan-compass/wiki/Getting-Started))

## The Feature
The feature we'll be implementing is a Course Search feature, which will let users choose a subject and a class number and get a list of all the professors that teach that class.

ADD IMAGE HERE

After reading our [Project Overview](https://github.com/SCE-Development/spartan-compass/wiki/Project-Overview), you might still be confused about how all these pieces fit together. On this page, we're going to walk through implementing a new feature completely, from frontend to backend, using most parts of the stack.

## Repo Layout/Overview

In the root directory of our project, you will find a `src` directory, where the source code of our web app resides. This is where we'll be spending most of our time.

- Under the `src` directory, we have 3 directories: `app`, `components`, and `lib`.

### Lib Directory

- The `lib` directory is where we place utility functions, helper modules, and other reusable code that is not directly related to a specific route or component.
- This directory may contain modules for database access, API utilities, or general helper functions that can be imported across the project to simplify and standardize code.
- For example under `lib/db/schema.ts` will contain our database schema for our app.

### Components Directory

- The `components` directory is where we store reusable UI components that can be shared across different pages and features of our application. These components can include buttons, modals, form inputs, and more.
- We use `shadcn` to install and manage common components. For example, to add a button component, you can run:

You can find more components at [shadcn UI components](https://ui.shadcn.com/docs/components/accordion).

```sh
pnpx shadcn@latest add button
```

### App Directory

- The `app` directory is where we define the routes of our project. Since SvelteKit uses file-based routing, our routes are determined by the file structure within this directory.

- You can think of routes as different pages or views in your application.

- For example, when we visit `https://sce.sjsu.edu/`, this is the root route.

- This corresponds to the root of our `app` directory. The `page.tsx` and `layout.tsx` files in the root of the `app` directory handle this root route.

- If we navigate to `https://sce.sjsu.edu/about`, this would be the `/about` route.

- To replicate this in Nextjs, we would create a directory under the `app` directory named `about`, and out page.tsx and layout.tsx in that directory would be responsible for rendering the content for the `/about` route.

To learn more about this, I highly recommend reading through the Nextjs [project structure docs](https://nextjs.org/docs/getting-started/project-structure), which also explain other reserved file names like `head.tsx`, `loading.tsx`, and `error.tsx` and their specific purposes in Next.js projects


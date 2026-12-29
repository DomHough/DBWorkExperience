# DB Work Experience

Build a Pokémon explorer with React and TypeScript over two work experience sessions. You'll start with a small change you can see in the browser, then use [PokéAPI](https://pokeapi.co/) to build a searchable list and a detail page.

The starter app includes a task board, checklists and 15 guides with code examples. You write the features as you work through the cards.

[Run locally](#run-locally) · [Use a dev container](#use-a-dev-container) · [Try a task](#try-a-task) · [Find a guide](#find-a-guide) · [Project layout](#project-layout)

![Session 1 task board with two tasks to do, the list page in progress and a background colour change marked done](images/board.png)

*The screenshots show sample progress. Your board starts with the tasks in To Do.*

## Run locally

Use **Node.js 22** and **pnpm**. If pnpm isn't available, run `corepack enable` first.

```bash
git clone https://github.com/DomHough/DBWorkExperience.git
cd DBWorkExperience
pnpm install
pnpm dev
```

Open the address Vite prints in the terminal, usually [localhost:5173](http://localhost:5173). Keep the terminal running while you edit. If you already have a copy of the project, start with `pnpm install` in its root folder.

## Use a dev container

If you're working in GitHub Codespaces or an editor with Dev Containers, open the repository in the [included container](.devcontainer/devcontainer.json). It installs dependencies and starts Vite automatically. Open port **5173** in the **Ports** panel. If the server hasn't started, run `pnpm dev` in the container terminal.

## Try a task

Select **Open Task Board** on the home page and choose your session. You can open **Session 2** without finishing Session 1.

For a first change, try **Change the background colour**. To practise adding a page, follow the example below.

1. In **Session 1**, open **Create the list page and route** and set **Status** to **In Progress**.
2. Read **Acceptance Criteria** before you start. For this card, a page with a heading and a short paragraph is enough. Fetching Pokémon data comes later.
3. Expand **Related Guides** and open **Creating a route and page**.
4. Make the change in your editor. Visit the new route in the browser and tick each criterion you've verified.
5. Once every box is checked, change **Status** to **Done**.

![Issue details for the list page, with two related guides and one of three acceptance criteria checked](images/task.png)

**Progress stays in this browser.** Use the same browser profile and project address to pick up where you left off. **Settings → Reset Tasks** clears the board's saved progress and leaves your source files alone.

## Find a guide

Open **Guides** in the sidebar to browse all 15 topics. Each guide opens beside the topic list so you can switch between explanations and code examples.

![Creating a route and page guide with the project files to edit and a TypeScript component example](images/guide.png)

You can also read the guides directly on GitHub.

- **New to the project?** Start with [the project layout](src/content/guides/project-layout.md) and [React basics](src/content/guides/react-basics.md).
- **Adding a screen?** Follow [creating a route and page](src/content/guides/creating-a-route-and-page.md) and [adding navigation links](src/content/guides/adding-navigation-links.md).
- **Working with data?** See [fetching API data](src/content/guides/fetching-api-data.md), [search and filtering](src/content/guides/search-and-filtering.md) and [saving browser data](src/content/guides/saving-browser-data.md).

## Project layout

The app uses React, TypeScript, React Router, Vite and Tailwind CSS. Use Tailwind utility classes in your components for styling.

| Location | What you'll find |
| --- | --- |
| [src/App.tsx](src/App.tsx) | Home page and routes |
| [src/pages/](src/pages/) | Pages for individual routes |
| [src/components/](src/components/) | Shared components, including the sidebar |
| [src/hooks/](src/hooks/) | Helpers for browser storage and page titles |
| [src/data/](src/data/) and [src/content/guides/](src/content/guides/) | Course materials that power the board and guides |

Keep your feature work separate from the task board and course materials. If you're using Codex, [AGENTS.md](AGENTS.md) explains how to ask for help with one task at a time.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm lint` | Check the code with ESLint |
| `pnpm build` | Check TypeScript and build the production files in `dist/` |
| `pnpm preview` | Serve the latest production build locally |

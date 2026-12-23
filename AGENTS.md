# Working on chuckreynolds.dev

A personal site and blog. Astro 7, Tailwind CSS 4, Markdown content. Static output, no tests.

## Check your change

- `npm run build`: also checks every post's frontmatter against the schema.

There is no test runner. Don't add one unless the task asks for it.

## Where things are

- `src/content/blog/`, `src/content/pages/`: posts and pages. Their schemas are in `src/content.config.ts` (`src/content/config.ts` is the older format; keep the two alike).
- `src/data/site-config.ts`: title, navigation, social links and the hero.
- `src/pages/`, `src/layouts/`, `src/components/`, `src/icons/`: Astro files.
- `src/styles/global.css` and `tailwind.config.cjs`: colours, fonts and typography.

## Rules

- Use the theme colours (`paper`, `ink`, `muted`, `rule`, `accent`), not fixed ones, and check both light and dark. Dark mode is `data-theme="dark"`.
- `.prettierrc` sets the style: tabs, no semicolons, 100 columns. Older files differ; don't reformat them along the way.
- A new post needs the next free `id`, a `title` and a `publishDate`.
- Don't rewrite the wording of existing posts unless the task asks for it.
- Merging to `main` deploys to production.

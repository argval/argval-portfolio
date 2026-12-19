# argval-portfolio

Personal portfolio website of [Anurag Vallur](https://github.com/argval),
an AI/ML Engineer based in Bengaluru.

## Status

Early development. The site is built on the Next.js App Router with the
project structure, fonts and theming in place; the portfolio content and
sections are being built on top of that foundation.

## Tech stack

| Layer | Choice |
| --- | --- |
| Framework | [Next.js 16.1.6](https://nextjs.org) (App Router) |
| UI library | [React 19.2.3](https://react.dev) |
| Language | [TypeScript 5](https://www.typescriptlang.org) |
| Styling | [Tailwind CSS 4](https://tailwindcss.com) (via `@tailwindcss/postcss`) |
| Fonts | [Geist](https://vercel.com/font) Sans & Mono, loaded with `next/font` |
| Linting | ESLint 9 with `eslint-config-next` |
| Package manager | [Bun](https://bun.sh) (`bun.lock` is committed) |

Dark mode follows the visitor's system preference
(`prefers-color-scheme`) through CSS variables defined in `app/globals.css`.

## Local development

Install dependencies and start the development server:

```bash
bun install
bun run dev
```

Then open [http://localhost:3000](http://localhost:3000) in your browser.
The page auto-updates as you edit files under `app/`.

Other scripts defined in `package.json`:

```bash
bun run build   # Production build (next build)
bun run start   # Serve the production build (next start)
bun run lint    # Lint the codebase (eslint)
```

## Project structure

```text
argval-portfolio/
├── app/
│   ├── layout.tsx    # Root layout, metadata and Geist font setup
│   ├── page.tsx      # Home page
│   ├── globals.css   # Tailwind import, theme variables, dark mode
│   └── favicon.ico
├── public/           # Static assets served from the site root
├── next.config.ts    # Next.js configuration
├── tsconfig.json     # TypeScript configuration
└── package.json      # Dependencies and scripts
```

## Author

Anurag Vallur — AI/ML Engineer, Bengaluru.
GitHub: [@argval](https://github.com/argval)

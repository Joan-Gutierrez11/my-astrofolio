# AGENTS.md

## Project Overview

My Astrofolio is a single-page portfolio with Spanish and English versions. It contains Hero, About, Projects, and Contact sections, in that order.

## Professional Context

The localized portfolio data covers the profile, projects, and work experience. Additional professional context is pending confirmation.

## Project Objectives

Present the profile, projects, and work experience in Spanish and English, and provide a way for visitors to get in touch through the contact form.

## Design Guidelines

Use **Engineering Minimalism** as the design standard for future UI work. The visual style is dark, technical, and professional.

- Draw inspiration from terminals, architecture diagrams, and engineering documentation.
- Put architecture first and organize the interface into modular components.
- Keep animations subtle and prioritize performance.
- Apply the same design language across the Spanish and English versions and reflect the developer's identity throughout the portfolio.

### Color palette

![Engineering Minimalism color swatches in table order](./docs/design-palette.png)

| Color | Hex | Use |
| --- | --- | --- |
| Near-black | `#10141C` | Surface |
| Charcoal | `#181D23` | Surface |
| Dark slate | `#1D242C` | Surface |
| Teal-green | `#00D19A` | Accent |
| Near-white | `#EDF6FA` | Primary text |
| Muted blue-gray | `#9CA6B5` | Secondary text |

### Current implementation

- DaisyUI uses a forced dark theme. The global stylesheet provides the Fira Code font and background image.
- The navbar uses `fixed top-0`. Give content containers `pt-16` to avoid overlap.

## Architecture and Technical Guidelines

- The stack is Astro 6, Vue 3 through `@astrojs/vue`, Tailwind CSS v4, and DaisyUI v5.
- The portfolio is implemented in `src/pages/index.astro`. The English route, `src/pages/en/index.astro`, re-exports the page with its locale.
- Astro i18n uses `defaultLocale: 'es'` and `prefixDefaultLocale: true`. The navbar links to `/` for Spanish and `/en` for English. Components read `Astro.currentLocale`.
- Translation messages live in `src/i18n/messages/{es,en}.json` and are loaded with `useTranslations(lang)(key)` from `@utils/i18n`.
- Localized content lives in `src/i18n/data/{es,en}.ts`. These modules export typed `Data` objects loaded through `useData(lang)`.
- The global types `Section`, `Data`, `Project`, `AboutMe`, and `WorkExperience` are defined in `src/types/global.d.ts`.
- The aliases `@components/`, `@layouts/`, `@styles/`, `@pages/`, `@assets/`, `@i18n/`, and `@utils/` map to their corresponding subdirectories in `src/` through `tsconfig.json`.
- Use `client:visible` or another Astro `client:` directive to hydrate Vue components.
- The contact form uses Formspree.

## Coding Standards

- Use four-space indentation as defined in `.editorconfig`.
- Name `.astro` and `.vue` components in PascalCase.
- Use Astro's generated `.astro/types.d.ts` for type imports.
- Use Tailwind utility classes for component styling. Keep the existing global CSS as the entry point for Tailwind and DaisyUI.

## Development Workflow

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Run the development server at `localhost:4321` |
| `pnpm build` | Build the project into `dist/` |
| `pnpm preview` | Preview the production build |
| `pnpm astro` | Run the Astro CLI, including commands such as `add` and `check` |

## Project Restrictions

- Configure DaisyUI in CSS via `@plugin "daisyui"`. The project has no Tailwind configuration file.
- Keep component styling in utility classes without adding separate stylesheets.
- Set `formEndpoint` in `src/layouts/Contact.astro` to a real Formspree ID before deploying.

## Testing and Quality

The project has no dedicated test, lint, or type-check scripts configured.

## Documentation

Use this file as the standing reference for future work in this repository. Keep it in English and communicate with the project owner in Spanish.

| File | Role |
| --- | --- |
| `src/pages/index.astro` | Passes `locale` to Layout and Sections |
| `src/pages/en/index.astro` | Re-exports the index for the English locale |
| `src/layouts/Sections.astro` | Renders the ordered sections with the navbar |
| `src/layouts/{Hero,About,Projects,Contact}.astro` | Defines each section's content layout |
| `src/utils/sections.ts` | Defines the ordered `Section[]` |
| `src/components/Navbar.astro` | Provides fixed navigation and the language switcher |
| `src/components/vue/Typed.vue` | Renders the terminal-style typed.js animation in Hero |
| `src/components/vue/Carousel.vue` | Renders the Swiper project carousel in Projects |
| `src/components/vue/Card.vue` | Renders project cards with Skill badges inside the carousel |
| `src/components/vue/Skill.vue` | Renders a Devicon skill badge with a tooltip |
| `src/components/vue/DecodeText.vue` | Renders the text scramble effect in About and Projects |
| `src/utils/icons.ts` | Provides the typed Devicon integration and the `IconName` type |
| `src/utils/utilities.ts` | Provides `getNestedProperty`, `readJsonFile`, and `capitalize` |
| `src/styles/global.css` | Configures Tailwind, DaisyUI, Fira Code, and the background image |

## Roadmap

Future improvements are pending confirmation.

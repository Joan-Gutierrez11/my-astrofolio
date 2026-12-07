# AGENTS.md

## Project Overview

My Astrofolio is a single-page portfolio with Spanish and English versions. It contains Hero, About, Projects, and Contact sections, in that order.

- Current public URL: [My Astrofolio](https://joan-gutierrez11.github.io/my-astrofolio/).
- The local checkout is in WSL. My Astrofolio V2 evolves the existing portfolio incrementally.
- Work as a senior software engineer specializing in software architecture, web development, and engineering best practices.

## Professional Context

- Name: Joan Gutiérrez.
- Professional experience: 3–5 years.
- Current role: Semi-Senior Systems Analyst.
- Target role: Software Engineer.
- Specializations: Software Architecture, Distributed Systems, and Data Engineering.
- Target job markets: Ecuador and international remote work.
- Availability: 5 hours per week.
- Professional stack: Laravel, PHP, Vue.js, Next.js, Inertia.js, MySQL, Kubernetes, GCP, and AWS.
- Experience includes messaging services, enterprise reporting, ERP, and legacy systems.

### Certifications and training

- AWS Academy Graduate - AWS Academy Data Engineering.
- Huawei Training.
- Web Application Technologies and Django.

Use confirmed information only for dates, specific competencies, institutions, and verification links.

## Project Objectives

Present the profile, projects, and work experience in Spanish and English, and provide a way for visitors to get in touch through the contact form.

### V2 target structure

1. Home
2. About Me
3. Professional Experience
4. Technical Expertise
5. Certifications & Training
6. Featured Projects
7. Engineering Labs
8. Technical Articles
9. Contact

Keep a single main page with section navigation and add standalone case study pages.

### Planned functional improvements

- Use **Software Engineer** as the fixed professional title.
- Add professional experience and certifications and training. Organize technical skills by competency.
- Improve project cards and add architecture diagrams and case studies.
- Bring the contact section into the dark theme and improve navigation and personal branding.
- Retain Spanish and English support.

## Design Guidelines

Use **Engineering Minimalism** as the design standard for future UI work. The visual style is dark, technical, and professional.

- Draw inspiration from terminals, architecture diagrams, and engineering documentation.
- Put architecture first and organize the interface into modular components.
- Keep animations subtle and prioritize performance.
- Apply the same design language across the Spanish and English versions and reflect the developer's identity throughout the portfolio.
- Preserve the dark theme, emerald primary color, technology-oriented aesthetic, terminal-style typing animation, top navigation, monochrome iconography, and project cards.

### Proposed V2 color palette

![Engineering Minimalism reference swatches for the first six colors](./docs/design-palette.png)

| Color | Hex | Use |
| --- | --- | --- |
| Near-black | `#10141C` | Navbar |
| Charcoal | `#181D23` | Main background |
| Dark slate | `#1D242C` | Cards |
| Emerald green | `#00D19A` | Primary color |
| Near-white | `#EDF6FA` | Primary text |
| Muted blue-gray | `#9CA6B5` | Secondary text |
| Dark blue-gray | `#303944` | Borders |

Proposed typography uses JetBrains Mono for headings and technical elements, and Inter for paragraphs and descriptions.

### Current implementation

- DaisyUI uses a forced dark theme. The global stylesheet provides the Fira Code font and background image.
- The navbar uses `fixed top-0`. Give content containers `pt-16` to avoid overlap.

## Architecture and Technical Guidelines

### Documented current architecture

- The stack is Astro 6, Vue 3 through `@astrojs/vue`, Tailwind CSS v4, and DaisyUI v5.
- The portfolio is implemented in `src/pages/index.astro`. The English route, `src/pages/en/index.astro`, re-exports the page with its locale.
- Astro i18n uses `defaultLocale: 'es'` and `prefixDefaultLocale: true`. The navbar links to `/` for Spanish and `/en` for English. Components read `Astro.currentLocale`.
- Translation messages live in `src/i18n/messages/{es,en}.json` and are loaded with `useTranslations(lang)(key)` from `@utils/i18n`.
- Localized content lives in `src/i18n/data/{es,en}.ts`. These modules export typed `Data` objects loaded through `useData(lang)`.
- The global types `Section`, `Data`, `Project`, `AboutMe`, and `WorkExperience` are defined in `src/types/global.d.ts`.
- The aliases `@components/`, `@layouts/`, `@styles/`, `@pages/`, `@assets/`, `@i18n/`, and `@utils/` map to their corresponding subdirectories in `src/` through `tsconfig.json`.
- Use `client:visible` or another Astro `client:` directive to hydrate Vue components.
- The contact form uses Formspree.

### V2 technical objectives

- Retain Astro after confirming the existing stack during the audit.
- Keep the architecture modular and maintainable, with reusable components.
- Implement responsive design, SEO and metadata, optimized images, and accessible animations.
- Use Astro Content Collections where appropriate.
- Use GitHub Actions for CI/CD and maintain GitHub Pages compatibility.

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

Make incremental, verifiable changes and document architectural decisions.

## Project Restrictions

- Evolve the existing project without rebuilding it from scratch.
- Framework migrations require justification and approval.
- Dependency changes and removal of existing functionality require approval.
- Use verified professional experience and results.
- Commits, pushes, and deployments require authorization.

- Configure DaisyUI in CSS via `@plugin "daisyui"`. The project has no Tailwind configuration file.
- Keep component styling in utility classes without adding separate stylesheets.
- Set `formEndpoint` in `src/layouts/Contact.astro` to a real Formspree ID before deploying.

## Testing and Quality

The project has no dedicated test, lint, or type-check scripts configured.

V2 targets WCAG 2.2 AA accessibility and a Lighthouse Performance score of at least 95. Playwright is the planned testing tool.

## Documentation

Use this file as the standing reference for future work in this repository. Keep it in English and communicate with the project owner in Spanish.

Document architectural decisions. Use Markdown and MDX for documentation, and Mermaid and the C4 model for architecture diagrams.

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

### First task (pending)

Perform a read-only technical audit of the existing repository when requested. Review the directory structure, framework and versions, dependencies, component architecture, styling, internationalization, navigation, content management, potential performance and accessibility issues, GitHub Pages and CI/CD configuration, technical debt, and reusable components.

Report the current state, strengths, identified problems, technical risks, recommendations, a prioritized backlog, files that would need changes, and effort estimates based on the five-hour weekly availability. Distinguish verified findings from assumptions. Leave all files untouched during the audit and wait for approval before implementation.

### Planned professional projects

- **EventHub**: Distributed Messaging Platform.
- **DataFlow**: Cloud Data Engineering Platform.
- **ReportFlow**: Enterprise Data & Reporting Engine.

Present these projects as planned until implementation is confirmed.

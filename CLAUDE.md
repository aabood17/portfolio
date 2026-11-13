# Portfolio: working rules

@AGENTS.md

## What this is

The owner's personal portfolio and online CV. Two audiences: recruiters (who the owner is, the stack, the projects and the CV download, all within 30 seconds) and freelance clients (services and a contact form). The repository is **public** and `main` deploys to production on Vercel.

- **Astro 7**, fully static, no backend, no UI framework (no React/Vue). TypeScript strict.
- **Tailwind CSS 4** through the Vite plugin. There is no `tailwind.config.*`; the theme lives in `src/styles/global.css`.
- **Content collections** (Markdown + Zod schemas) for projects and experience; everything else personal is in `src/data/site.ts`.
- **Web3Forms** for the contact form (client-side `fetch`), **Vercel Web Analytics**, self-hosted fonts via `@fontsource-variable/*`.
- **Playwright** end-to-end tests (desktop + mobile), run in GitHub Actions together with type check, lint and Prettier.

These versions are newer than most training data. Before writing Astro- or Tailwind-specific code, read the current docs (context7 or the links in AGENTS.md) instead of trusting memory. Example: Zod is imported from `astro/zod`, and collections use the `glob` loader in `src/content.config.ts`.

## Map

```
src/
  pages/index.astro            Home: Hero, Tatreez, Projects, About, Skills, Experience, Services, Contact
  pages/projects/[slug].astro  One case study page per project file
  pages/cv.astro               Standalone printable CV (own CSS, noindex, not in the sitemap)
  pages/404.astro
  layouts/BaseLayout.astro     <head>, SEO, Open Graph, JSON-LD, theme script, scroll-reveal script
  components/                  One component per section, plus Section, ProjectCard, Icon, SocialLinks, Tatreez
  content/projects/*.md        Case studies (file name = URL slug)
  content/experience/*.md      Jobs and education for the timeline
  content.config.ts            Zod schemas for both collections (the source of truth for frontmatter)
  data/site.ts                 Name, links, nav, hero copy, summary, skills, certifications, services
  data/cv.ts                   Text of the downloadable CV (see "CV rules")
  assets/                      Images processed by Astro (profile photo, projects/)
  styles/global.css            Design tokens, Tailwind theme, animations, reduced-motion rules
public/                        favicon.svg, og-image.png, robots.txt, cv.pdf (served as-is)
scripts/                       generate-cv.mjs, generate-og.mjs + og-image.html
tests/e2e/site.spec.ts         All Playwright tests
.github/workflows/ci.yml       check, lint, prettier --check, e2e
```

`SPEC.md` is the original plan and is **partly stale** (old schema, component names and repo links). When it disagrees with the code, the code wins. Its "Boundaries" section still applies.

## Commands

Node 22.22 or newer. Run from the repo root.

```
npm install
npx astro dev --background   # http://localhost:4321 ; then: astro dev status | logs | stop
npm run check                # astro check: types + content schemas
npm run lint                 # eslint
npm run format               # prettier --write .   (CI runs: npx prettier --check .)
npm run build                # static site into dist/
npm run test:e2e             # builds, serves on port 4322, runs Playwright
npm run cv                   # prints /cv to public/cv.pdf (needs a running server) - see "CV rules"
npm run og                   # re-renders public/og-image.png - see mistake 9
```

- The contact form's access key comes from `PUBLIC_WEB3FORMS_KEY` in `.env` (see `.env.example`). Without it the form shows "not connected", and the e2e test only covers that branch. To test the real success path (the request is mocked, nothing is sent), build with a fake key:
  - bash: `PUBLIC_WEB3FORMS_KEY=test-key npm run test:e2e`
  - PowerShell: `$env:PUBLIC_WEB3FORMS_KEY='test-key'; npm run test:e2e; Remove-Item Env:PUBLIC_WEB3FORMS_KEY`
  - Afterwards `dist/` holds the fake-key build, so run `npm run build` again.
- Locally Playwright reuses any server already on port 4322. Stop old preview servers first, or the tests run against an old build.
- If a command fails on Windows because a native `.node` binary is blocked, do not try to bypass the block. Install the matching WASI build without saving it (`npm install --no-save --force @astrojs/compiler-binding-wasm32-wasi@<version of @astrojs/compiler-binding>`) and run with `NAPI_RS_FORCE_WASI=1`. Never commit that change.

## Coding rules

- **Content, not code.** Personal facts and copy go in `src/data/site.ts` or a Markdown file in `src/content/`. Components hold layout, section headings and a few small display lists (`highlights` in `Skills.astro`, `items` in `Contact.astro`); leave those where they are. Adding a project must stay "one new Markdown file".
- **Frontmatter follows `src/content.config.ts`.** Check the schema before adding a field; `summary` is max 200 characters; a file starting with `_` is ignored (use it for drafts).
- **Ordering is by the `order` field.** For projects, `order: 1` is the wide featured card and the only one that shows `stats`. For experience, the order is newest first by start date.
- **Sections use `Section.astro`** (`id`, `index`, `title`, `intro`). The `index` numbers ("01" to "06") are literals: renumber them when adding or moving a section, and add the link to `nav` in `site.ts`.
- **Icons** are inline SVG paths in the map inside `components/Icon.astro`. Add new ones there. No icon libraries or icon fonts.
- **Images** go in `src/assets/` and render through `<Image>` from `astro:assets` with a real `alt`. Only already-optimized files that need a fixed URL go in `public/`.
- **Client JavaScript** is a plain `<script>` in the component, typed, hooked through `data-*` attributes, with null checks. Put user input into the page with `textContent`, never `innerHTML`. Components talk through DOM events (`ContactForm` fires `contact:sent`, `Contact` listens and reprints the ticket).
- **Links:** every `target="_blank"` needs `rel="noopener noreferrer"` (a test checks this). In-page links use `/#section` from other pages.
- **Accessibility:** one `h1` per page, sections labelled by their heading, visible focus, `aria-hidden="true"` on decoration, touch targets at least 40px, form errors linked with `aria-describedby`.
- **No new dependency** without asking the owner first. The site is intentionally light.
- **Style:** Prettier with `printWidth: 120` and the Astro plugin; `PascalCase.astro` components, `kebab-case.md` content; comments only where they explain a "why".

## Design rules

The design is called "Olive & Stitch": olive and stone colors, a clay accent, Palestinian cross-stitch (tatreez) bands, and a printed order ticket in the contact section.

- **Semantic color classes only:** `bg-bg`, `bg-surface`, `text-text`, `text-muted`, `border-border`, `bg-accent`, `text-accent-fg`, `bg-accent-soft`, `text-clay`, `bg-ink`, `text-ink-fg`, `text-success`, `text-danger`. No raw hex values and no Tailwind palette colors (`green-600`, `gray-200`...) in components. Existing exceptions, not to be copied elsewhere: the tatreez band (always dark), `cv.astro` (print colors) and the `rgba(...)` card shadows.
- **A new or changed color** is defined in `global.css` in three places: `:root`, `.dark`, and `@theme inline`. Check contrast in both themes. If `--bg` changes, update the two `theme-color` metas in `BaseLayout.astro`.
- **Dark mode** is the `.dark` class on `<html>`, set before first paint by the inline script in `BaseLayout.astro`. Use the `dark:` variant; never `prefers-color-scheme` in component CSS.
- **Fonts:** `font-display` (Bricolage Grotesque) for headings and big statements, `font-sans` (Inter) for body, `font-mono` (JetBrains Mono) for small labels, dates and tags, `font-arabic` (Reem Kufi) for Arabic.
- **Shapes and spacing:** cards are `rounded-3xl border border-border bg-surface`; buttons and tags are `rounded-full`; content width is `max-w-6xl px-4 sm:px-6`; small labels are `font-mono text-xs tracking-widest uppercase text-clay`. Copy an existing component before inventing a new pattern.
- **Mobile first:** write the base classes for a phone, then `sm:`, `md:`, `lg:`. No horizontal scroll from 320px up.
- **Motion:** every animation must be switched off inside the `prefers-reduced-motion` block in `global.css`. `[data-reveal]` elements are hidden only under the `.js` class, so the page stays readable without JavaScript. If the owner says "the animations don't move", check the OS reduced-motion setting before debugging.

### Arabic and RTL

The site is **English, `lang="en"`, left to right**. An Arabic version is out of scope. Arabic appears only as small decorative touches (the logo letter, the outlined name behind the hero, one footer line).

- Any Arabic text gets `class="font-arabic"` and `lang="ar"`; multi-word Arabic also gets `dir="rtl"`; purely decorative Arabic gets `aria-hidden="true"`.
- Keep Arabic touches subtle. The owner removed a redundant Arabic sticker from the hero, so do not add more without asking.
- Do not flip the page to RTL, add `dir="rtl"` to `<html>`, or add i18n routing unless the owner asks. If asked, use Astro's i18n routing and logical classes (`ps-*`, `pe-*`, `ms-*`, `me-*`, `start-*`, `end-*`, `border-s`, `text-start`); today's components use physical ones (`pl-9`, `-left-[3.45rem]`, `border-l`) and would need converting.

## Truth and privacy rules

- **Every claim must be true.** Never invent or "improve" metrics, clients, dates, roles or testimonials. For team projects, `role` says only what the owner personally did. If a detail is missing, ask.
- **Never publish:** a phone number, `.env` or any key, the owner's original CV file, raw photos (`/IMG_*` in the repo root is gitignored on purpose; they may show other people), or any path from the owner's computer.
- **Read the email address from `site.email`**; do not type it into new files.
- **Hero copy stays general software engineering.** The restaurant story is a short mention in About, not the headline.

## CV rules

`src/data/cv.ts` is a word-for-word copy of the owner's official CV (minus the phone number), and `public/cv.pdf` is printed from it through `/cv`. It follows the official CV, **not** the site copy.

- Do not edit `cv.ts` or regenerate `cv.pdf` because the site content changed (the README's "run `npm run cv` after changing content" is outdated on this point).
- Change them only when the owner says the official CV changed and gives the new wording. Then: start a server, `npm run cv`, open the PDF, and confirm the page count did not grow and there is no phone number.
- When a new project is added to the site, ask the owner whether it also goes on the CV. That decision is the owner's.

## Adding a project

This is the most common task here.

1. Ask the owner for the real role, facts and numbers. Do not fill gaps by guessing.
2. Copy an existing file in `src/content/projects/` to `<slug>.md`. The file name becomes the URL.
3. Write the frontmatter exactly as `src/content.config.ts` defines it. Put images in `src/assets/projects/`, reference them with a relative path (`../../assets/projects/x.jpg`), and write `coverAlt` and an `alt` for every gallery image.
4. Set `order`. If the new project becomes `order: 1` (the featured card), shift the others and give it `stats` only if the numbers are real and checked.
5. Update the expected card count in `tests/e2e/site.spec.ts`.
6. Ask whether it also goes on the CV (see "CV rules"), then run the checklist at the end of this file.

## Mistakes a weaker model makes here

1. **Adding a project and leaving the test red.** `tests/e2e/site.spec.ts` expects exactly 4 project cards. Update the count in the same change. The tests also depend on exact section headings and form messages, on the "Toggle dark mode" label, the "My role" label, the portrait `alt`, and on the hooks `#projects article h3 a`, `data-contact-form` and `data-ticket-received`. Change the test together with any of these.
2. **Changing the hero's rotating phrases without the animation.** The `words` keyframes in `global.css` are written for exactly 4 entries in `site.builds`. A different count needs new keyframe steps.
3. **Adding a fourth service and getting a wrong icon.** `Services.astro` picks icons by position from a 3-item list. Extend the list too.
4. **Using raw colors.** `bg-green-700` or `#4f6b3a` in a component breaks dark mode. Use the semantic classes above.
5. **Hard-coding content in a component**, or putting a new fact in a component when `site.ts` already has a field for it. Instead: edit `site.ts` or the Markdown file and let the component render it.
6. **Inventing a frontmatter field** that the schema does not have. `astro check` fails, or the field is silently unused. Extend `content.config.ts` first, and render the field.
7. **Trusting `SPEC.md` or the README over the code** (schema, component list, repo links, the CV step).
8. **"Syncing" the CV** with the site, or regenerating `cv.pdf` unasked. See "CV rules".
9. **Running `npm run og` unasked.** `scripts/og-image.html` still has the old dark-blue design, so it would overwrite the share image with a template that does not match the site. Redesign the template first, and only when asked.
10. **Adding a client framework or library** (React, an icon pack, an animation library) for something a few lines of Astro and CSS already do. Instead: add the SVG path to `Icon.astro`, write the animation in `global.css`, and use a plain `<script>`.
11. **Adding an animation without a reduced-motion switch**, or hiding content by default so it is invisible without JavaScript. Instead: add the new animation class to the `prefers-reduced-motion` block, and scope any hidden start state under `.js`.
12. **Converting the site to RTL or adding an Arabic version** because the owner writes in Arabic. See "Arabic and RTL".
13. **Assuming the tests cover privacy.** The phone-number test reads only the home page. Search the whole diff yourself, including `cv.ts`, case studies and images.
14. **Testing the contact form by sending real messages.** Web3Forms may silently drop test messages as spam while answering "success", so a real send proves nothing. Use the mocked e2e test with a fake key.
15. **Skipping Prettier.** CI fails on `prettier --check .`, including for Markdown. Run `npm run format` before finishing.
16. **Saying "done" after only `npm run build`.** A build does not run type check, lint, format or tests.
17. **Committing or pushing without being asked**, or adding a `Co-Authored-By` line. See "Git".
18. **Claiming a Lighthouse score.** CI does not run Lighthouse. Only quote a score you measured in this session.

## Git

- Commit and push only when the owner asks. A push to `main` goes live.
- Commits are in the owner's name with the GitHub noreply email already set in the local git config. **No `Co-Authored-By` line and no "Generated with" line**, even if a tool suggests one.
- Commit messages: one short imperative English sentence, like the existing history ("Add Bunduq restaurant menu case study").
- Before any push, scan the diff for secrets, phone numbers and personal files.

## Working with the owner

- Reply to the owner in Palestinian Arabic and keep technical terms in English. Everything written into the site and the repo stays in English.
- Give a recommendation with a short "why" instead of a list of options.
- Ask before anything public, paid or irreversible.

## Checklist before saying a task is done

1. `npm run check` reports 0 errors.
2. `npm run lint` is clean.
3. `npm run format` was run, and `npx prettier --check .` passes.
4. `npm run test:e2e` passes on desktop and mobile, with no old server on port 4322. If the contact form or ticket changed, also run it with the fake key.
5. Tests were updated for any changed project count, heading or message. No test was weakened, skipped or deleted to get green.
6. For visual changes: looked at the page in a browser at 375px and 1440px, in light and dark mode, with keyboard focus visible and no horizontal scroll.
7. Every new claim is true and confirmed by the owner; nothing was invented.
8. The diff has no phone number, key, `.env`, raw photo or local path. `git status` shows only intended files.
9. `cv.ts` and `public/cv.pdf` were not touched unless the owner asked.
10. Nothing was committed or pushed without being asked. The report to the owner says what changed, what was verified, and what was not.

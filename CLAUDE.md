# Project conventions

> **Shared conventions:** before writing, editing or reviewing code, load the `coding-conventions` skill (cross-project rules for every language). This file only adds what is specific to this project and wins on any conflict.

SvelteKit 3, Svelte 5 runes, TypeScript and SCSS, built statically with `adapter-static` and published to
GitLab Pages.

## Language

Key names are namespaced by prefix: `landing_*` for the site chrome and `projects_*` for project
descriptions. Both locales carry the same keys, in the same order, split into blank line separated groups:
the project descriptions, then one group per section of the landing page, roughly in the order the visitor
meets them. A new key joins its group.

New words that trip the spell checker go in `.cspell.json`, which runs over `locales/**` on push.

There is one page and one URL, whatever the language. Paraglide runs the `localStorage`, `preferredLanguage`
and `baseLocale` strategies, in that order (`vite.config.ts`). The key is `portfolio:locale`. The switch in
the header is a button that calls `setLocale()`, which stores the choice and reloads the page.
`src/hooks.ts` (de-localisation for routing) and `src/hooks.server.ts` (Paraglide middleware,
`%paraglide.lang%` and `%paraglide.dir%` in `app.html`) stay in place.

The prerender is English only, and a browser cannot repair attributes when it hydrates different text over
it. `#lib/locale.svelte.ts` therefore pins `getLocale()` to the base locale for the first render and
`+layout.svelte` reveals the real one in `onMount`, rebuilding the tree once inside a `{#key}` block. Anything
that reads the locale at module load time would see the base one: read it in a component instead.

The title, the description, the Open Graph and the Twitter tags live in `app.html`, in English only: they are
not Paraglide messages. There is no `canonical` link.

## External network calls

Three services are read: the blog feed, the GitLab API and the GitHub API. All three answer with
`Access-Control-Allow-Origin: *`, so no proxy is involved. They are read **on every page load**, from the
browser, so the blog cards and the latest commit are never staler than the visit (deploys only happen on
tags). On failure the commit card disappears and the hero falls back to one column; the blog keeps its heading
and its link. Parse feeds with `DOMParser`, never an XML library.

## Design tokens

Colours, radii and durations are CSS custom properties emitted by `src/lib/styles/_colors.scss`. The active
palette is "paper and phosphor"; three alternates, the previous indigo identity among them, sit commented
above it in that file. Keep them in sync if the token list changes.

Two typefaces, each with a job. Newsreader (`var(--font-body)`) sets everything written for the reader:
headings, descriptions, the blog. JetBrains Mono (`var(--font-mono)`) sets everything the interface says:
navigation, buttons, chips, dates, the commit, the version. Keep monospace for that voice, never as
decoration. Both are self hosted variable fonts in `static/assets/fonts`.

- Solid colour: `colors.getThemedColor( "primary" )`
- Translucent colour: `colors.getThemedAlpha( "primary", 0.5 )`, because `rgba()` cannot take a `var()`
  argument

`colors.emitPalettes()` is called exactly once, from `globals.scss`. Calling it from another entry point
would duplicate the whole token layer in that bundle.

Spacing and breakpoints are deliberately **not** abstracted: write `1.5rem` and
`@media screen and (max-width: 768px)` inline. A Tailwind migration is planned, so helpers around those values
would only be thrown away.

## Stylesheets

A component's rules live in its own `<style lang="scss">` block, next to the markup they describe.
`src/lib/styles` keeps only what is genuinely shared:

- `globals.scss`: reset, typography, base elements, section chrome; `@use`s the partials below and is
  imported by `+layout.svelte`
- `_colors.scss`: the palette, the token layer, and the accessors
- `_fonts.scss`: the `@font-face` declarations
- `_buttons.scss`: the `pill()` and `pillGhost()` mixins, included by the three components that render a call
  to action

`src/lib/styles` is a Sass load path (see `vite.config.ts`), so a component writes `@use "colors"` with no
relative path. `_colors.scss` emits nothing at module load, so that `@use` costs nothing.

No styling class: the markup stays plain semantic HTML and the selectors reach it through its structure.
Scoping does the qualifying, so write `nav > ul`, not `header nav > ul`. One class exception: the `show` class
the header toggles on its menu.

### Reaching across a component boundary

Svelte scopes a selector to the markup of the component it is written in. A component that renders its
children through a snippet splits one path between two scopes, and neither side can match the whole path. No
component does this today; follow these rules when one does again. `:global()` bridges that, under two
constraints:

- It may only **open or close** a selector sequence, never sit in the middle.
  `section > :global(div) > li` does not compile.
- The compiler drops a selector whose scoped part it cannot statically match.
  `:global(section#projects > div > ul) > li` looks legal and is silently pruned, because the `<li>`'s parent
  in the template is a component, not a `<ul>`.

So make the **whole** path global for the element that straddles the boundary, and keep everything below it
scoped:

```scss
:global(section#projects > div > ul > li)
{
    // the card box
}

li > img
{
    // its contents, plain scoped selectors
}
```

The other direction works without ceremony: a wrapper reaches the items it was handed with `:global` at the
end of the sequence, `ul > :global(li)`. The hero notices the commit card is missing with
`&:not( :has( > :global(aside) ) )`.

### Declaration order

Declarations are sorted **in a staircase**: ascending by property name length, then by line length when two
names are the same length. One unbroken staircase per block, colours included: no blank line ever splits a run
of declarations. The media queries and the nested selectors follow, each after a blank line. Sorting by name
length keeps a shorthand ahead of its own longhands (`border` before `border-color`), so the cascade survives.

```scss
li span
{
    gap: 0.5rem;
    color: colors.getThemedColor("primary");
    display: inline-flex;
    font-size: 0.85rem;
    font-weight: 600;
    align-items: center;
}
```

The token emission in `_colors.scss` is the one exception: its `:root` block groups the custom properties by
what they configure.

Never give a partial the same module name as a non partial in the same folder. Sass resolves `@use "x"` to
`x.scss` over `_x.scss` and silently drops the partial from the bundle, which type checks, lints and builds
without a word.

## Imports

The `sanitize.css` imports of `+layout.svelte` are not load bearing (`:where()` rules over disjoint
properties): sort them like any other run.

## Page weight

Anything sizeable and optional goes behind a dynamic `import()`, the way PhotoSwipe and its stylesheet already
do.

## Icons

Icons are inline SVG, compiled at build time by `unplugin-icons` from the Iconify data packages. Nothing is
fetched at runtime and only the glyphs actually used ship.

- Brand glyphs: Simple Icons, whether the mark stands for a technology in `data/skills.ts` or for a
  destination in a link.
- UI glyphs: Tabler, `import IconCode from "~icons/tabler/code"`, then `<IconCode aria-hidden="true" />`.

A glyph is only compiled from a static import, which is why the skill registry is TypeScript rather than JSON.
`data/skills.ts` `satisfies Record<string, Skill>`, so a skill added without its icon fails `npm run check` on
its own line. Check the slug on simpleicons.org first: some brands have been withdrawn from the set (LinkedIn,
which is why that one contact link falls back to Tabler).

Simple Icons glyphs are monochrome and follow `currentColor`. A skill that shows its brand colour carries a
`color` in its entry: those values are data, the one place a colour literal is allowed. They reach the glyph
as a `--brand` custom property through `brandStyle()` from `#lib/skills.ts`, blended with the theme's ink:

```scss
color: color-mix(in oklab, var(--brand, currentColor) 50%, colors.getThemedColor("foreground-alt"));
```

Painting the raw brand colour made several glyphs vanish: MariaDB's navy on the dark theme, JavaScript's
yellow on the light one.

Icons size themselves in `em` (1.2em by default). A parent resizes one with `:global` at the end of the
sequence: `li > :global(svg)`. `font-size` scales it like the text, `width` and `height` pin it.

## Checks

```bash
npm run check && npm run lint && npm run check-spell
```

`vite.config.ts` passes `preprocess: vitePreprocess()` to `sveltekit()`. Without it `svelte-check` silently
skips every component using `<style lang="scss">`.

## Audit

Every URL read from a third party (the feed, the GitLab and GitHub APIs) goes through `toSafeUrl()` from
`#lib/url.ts` before reaching an `href` or a `src`.

## Preview

`vite preview` caches the file listing at startup: after a rebuild it keeps serving the previous `index.html`
and every asset 404s. Ask the user to restart it after each build.

## End to end tests (Playwright)

`tests/e2e/navigation.spec.ts` runs against `vite preview` and covers the paths a visitor actually takes. Keep
it short: this is a portfolio, not a product.

- Assert on hrefs rather than opening real external sites.
- Tests read the English strings, since the config pins `locale: "en-GB"`.
- Scroll driven behaviour is verified here rather than in a preview pane: a browser that is not compositing
  frames fires no `scroll` events and never animates a smooth scroll.

## Links

`rel="external"` on external links also satisfies ESLint's `no-navigation-without-resolve`.

## Structure

```
src/
  app.html              Shell, plus the blocking theme script
  hooks.ts              Locale de-localisation for routing
  hooks.server.ts       Paraglide middleware
  env.ts                Environment variables, public and static
  lib/
    cache.ts            Short lived session cache for the network reads
    commit.ts           Latest public commit, fetched in the browser
    feed.ts             Blog feed fetching and parsing, browser only
    links.ts            Every external destination, in one place
    locale.svelte.ts    Locale pinned to English until mount, then revealed
    projects.ts         Project images and descriptions
    skills.ts           Registry accessors over the skill data
    theme.svelte.ts     Colour scheme store
    components/         One file per component: markup, logic and its styles
    data/               projects.ts, skills.ts
    images/             Project screenshots, matched by file name
    styles/             Only the shared rules, see above
    types/              One type per file
  routes/
    +layout.svelte      Global CSS, header, footer
    +layout.ts          Prerender option
    +page.ts            Landing page data, static only
    +page.svelte        The whole site: hero, projects, skills, blog, contact
tests/e2e/              The Playwright spec
```

The site is a single page. Navigation is made of fragments, so a new section means a new `id` and a matching
entry in `Header.svelte`.

Adding a project means touching four files: `data/projects.ts`, the screenshot in `lib/images/<key>.webp`, and
the `projects_<key>` message in both locales. Declaration order in `data/projects.ts` is display order;
`featured: true` moves a project into the alternating rows at the top, which hold three.

Skills marked `core: true` in `data/skills.ts` are listed under the everyday group, ahead of the rest, which
sits in a `<details>` folded by default.

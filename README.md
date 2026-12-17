# cheminfo-font

SVG icons for scientific applications: NMR, mass spectrometry, chemical structures, lab tools and
more. They are published as one CSS file and as React components.

## Use an icon

Every icon is named after its path in `src`: `src/nmr/peak-picking.svg` is `nmr-peak-picking`.

```html
<link rel="stylesheet" href="node_modules/cheminfo-font/dist/style.css" />
<span class="ci-icon ci-icon-nmr-peak-picking"></span>
```

```jsx
import { SvgNmrPeakPicking } from 'cheminfo-font';

<SvgNmrPeakPicking title="Peak picking" />;
```

To browse every icon with its name, run `npm run build` and open `docs/index.html`.

## Add an icon

1. Check that it does not exist yet: search `src` and look at `docs/index.html`.
2. Draw it in `src/<category>/<name>.svg`, lowercase kebab-case, on a 1000×1000 canvas
   (`viewBox="0 0 1000 1000"`), with `fill="currentColor" stroke="currentColor"`.
3. Follow the design guidelines in [CLAUDE.md](CLAUDE.md): stroke widths, molecules, arrows,
   labels and spectra. Copy shared parts from an existing icon rather than redrawing them.
4. Run `npm run build` and open `docs/index.html` to check the icon among the others.
5. Open one pull request per icon, containing only the source SVG, titled `feat: add <name> icon`.

### With Claude Code

The repository ships a `create-icon` skill in
[`.claude/skills/create-icon`](.claude/skills/create-icon/SKILL.md). Ask Claude Code for an
icon ("create an icon for NMR peak integration") and it checks for duplicates, draws the icon in
the house style, builds it, shows a preview and opens the pull request.

## Build

`npm run build` writes:

- `svg/`, the optimized SVGs;
- `dist/style.css`, one class per icon, with the SVG inlined;
- `lib-react-esm/` and `lib-react-cjs/`, the React components;
- `docs/`, the preview pages.

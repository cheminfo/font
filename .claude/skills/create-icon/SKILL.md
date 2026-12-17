---
name: create-icon
description: Create, modify or fix an SVG icon in cheminfo-font. Checks that the icon does not already exist, draws it in the house style, builds, previews it, and opens one pull request per icon. Use whenever somebody asks for a new icon, a variant of an icon, or a change to an existing one.
---

# Create an icon

The design rules live in `CLAUDE.md` § Design guidelines, and they apply to every icon. This
skill is the procedure: follow the steps in order.

## 1. Check the request first

- Search for an existing icon with every word of the request, and with its synonyms:
  `find src -iname '*<word>*'`. Then look at the whole set in `docs/index.html`, after a build.
- **When a similar icon exists, stop.** Name it (its path, its CSS class and its React
  component) and ask whether a new icon is really needed.
- When the request looks like a mistake (the wrong category, a name that clashes with an existing
  icon, a technique the icon would misrepresent), say so before drawing.

## 2. Choose the path, which is the public name

- `src/<category>/<name>.svg`, all lowercase, in kebab-case. Use an existing category (`ls src`).
  Create a new folder only for a new technique.
- The path becomes both names users write: `src/nmr/peak-picking.svg` is the CSS class
  `ci-icon-nmr-peak-picking` and the React component `SvgNmrPeakPicking`. A rename later breaks
  every user, so choose the name carefully.
- The build skips any file with `.ori.` in its name. Use that to keep an original next to the icon.

## 3. Start from the closest existing icon

Open 2 or 3 icons of the same category and reuse their geometry and stroke widths. Never redraw
a shared part: copy it from its reference icon.

| Part | Copy it from |
| --- | --- |
| Benzene ring with an aromatic circle, the down arrow, a text label | `src/chem/inchi.svg` |
| Zigzag chain, a SMILES label | `src/chem/smiles-molecule.svg` |
| Mass spectrum axis and the `m/z` label | `src/mass/impurities.svg` |
| Magnifier (lens and handle) | `src/cheminfo/search-sdf.svg` |
| 1H-like and 13C-like NMR spectra | `src/nmr/prediction.svg` |

## 4. Draw it

- Root element:
  `<svg xmlns="http://www.w3.org/2000/svg" fill="currentColor" stroke="currentColor" viewBox="0 0 1000 1000">`.
- No colour, no `<style>`, no embedded image, and no font other than `sans-serif`. The icon must
  take the colour of the text around it.
- Add a short XML comment above each part (`<!-- Downward arrow -->`). The build strips
  comments, and they make the next change easy.
- Compute coordinates; don't guess them. Check the following before building:
  - the content spans the canvas with a margin of 30–50, counting half of each stroke width;
  - the hexagon side equals the bond length, every angle is 120°, and substituents are radial;
  - labels and shapes never overlap, and the gaps between them are even.

## 5. Build and look at it

```sh
npm run build        # writes svg/, dist/style.css, docs/ and the React components
open docs/index.html # every icon at 32 px, next to its neighbours
```

- The icon is used at text size, so check that it reads at 32 px and that its line weight
  matches its neighbours.
- Without a browser, render it and look at the picture
  (`rsvg-convert` comes from librsvg: `brew install librsvg`):

  ```sh
  rsvg-convert -w 512 -h 512 -b white src/<category>/<name>.svg -o /tmp/icon-<name>-512.png
  rsvg-convert -w 32 -h 32 -b white src/<category>/<name>.svg -o /tmp/icon-<name>-32.png
  ```

- Show the result to the person who asked, and iterate until they accept it.

## 6. One pull request per icon

```sh
git switch master && git pull --ff-only
git switch -c feat/<name>-icon
git add src/<category>/<name>.svg
git commit -m "feat: add <name> icon"
git push -u origin feat/<name>-icon
gh pr create --title "feat: add <name> icon" --body "<one line: what the icon shows>"
```

- **Commit only the source SVG.** `npm run build` rewrites the tracked files in `docs/`, so leave
  them out of the commit.
- To change an existing icon, keep its file name and use `fix: <what changed> in the <name> icon`.
- When several icons are requested, make one branch and one pull request for each.
- release-please reads the conventional-commit prefix to bump the version and write the
  changelog, so use `feat:` or `fix:` exactly.

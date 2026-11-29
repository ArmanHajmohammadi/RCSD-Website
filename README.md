# RCSD course website

Interactive chapters for **Reinforced Concrete Structures Design** (Department of Civil Engineering,
Sharif University of Technology). Instructor: Prof. Kiarash Mohtasham Dolatshahi. Teaching assistant:
Arman Hajmohammadi.

Live site: https://armanhajmohammadi.github.io/RCSD-Website/

## Structure

```
index.html            Course home (landing page). All chapter cards and the roadmap are rendered
                      from the CHAPTERS array in its <script>; people and references from CONFIG.
404.html              "Page not found" page (works at any depth on GitHub Pages).
logo.png              Logo, also used as the favicon.
Kiarash.jpg           Instructor photo (placeholder; overwrite with a file of the same name).
Arman.jpg             TA photo. The page tries Arman.jpg, then Arman.png, then shows initials.
NN - <Title>/         One folder per chapter, numbered with the course numbering below.
  index.html          The chapter: one self-contained interactive page.
  .gitkeep            Only in empty (coming-soon) folders, so Git keeps them. Never published.
.github/workflows/deploy.yml   Builds and deploys the site on every push to main.
.github/redirects/    Redirect pages for old chapter URLs (copied to the same paths when deploying).
.nojekyll             Disables Jekyll if the site is ever served from a branch.
```

Photos can be replaced at any size or aspect ratio: the frame crops them (`object-fit: cover`), and the
crop point is `focal` in `CONFIG.people` (for example `'50% 20%'` keeps more of the top).

## Chapter numbering

The course numbering is:

| # | Chapter | # | Chapter |
|---|---|---|---|
| 01 | Materials | 08 | Slender Columns |
| 02 | Flexural Analysis and Design of Beams | 09 | Analysis and Design of Slabs |
| 03 | Analysis and Design of One-Way Slabs | 10 | Analysis and Design for Torsion |
| 04 | Serviceability | 11 | Footings and Foundations |
| 05 | Shear and Diagonal Tension in Beams | 12 | Retaining Walls |
| 06 | Bond, Anchorage, and Development Length | 13 | Seismic Design |
| 07 | Analysis and Design of Short Columns | | |

Rules:

- **Course chapter numbers** use this table everywhere: folder names, the home page's `CHAPTERS`
  array, each page's pill (`Ch. 5 · Shear`), header label, meta description and `<title>`.
  Write "Ch. 5" in running text and pills, and "05" for large numerals, cards and folder names.
- **Citations of other documents keep their own numbers**: Nilson chapters, sections, equations and
  figures ("Nilson Ch. 5", "§5.3b", "Eq. 5.21"), ACI chapters and sections ("ACI 318-25 Chapter 23",
  "9.9.1.1"), and page numbers ("p. 26").
- The RCSD course notes PDF still uses the old numbering (short columns are "Ch. 8" inside the PDF), so
  a page that cites the notes names the chapter as well, for example
  "RCSD notes, Ch. 7 (Short Columns), PDF pp. 67–70".
- Section and tab numbers inside a chapter page (01–10) are not chapter numbers.

## Adding or publishing a chapter

1. Put the chapter's `index.html` in its folder (for example `06 - Bond, Anchorage, and Development Length/`)
   and delete that folder's `.gitkeep`.
2. In the root `index.html`, find the chapter in `CHAPTERS` and set `status: 'live'`. Fill in
   `description`, `topics` (3–4), `code`, `nilson`, `practice` and `tool`, and set `preview` to the key
   of a drawing in `PREVIEWS` (add one, or leave it empty).
3. In the chapter page, link back to the home page with relative links only (`href="../"`), never a
   path starting with `/`: the site lives under `/RCSD-Website/`. Copy the header button, footer link,
   and theme script from an existing chapter so the light/dark choice carries across pages.
4. Commit and push to `main`. The workflow publishes everything except repo files (`.git`, `.github`,
   `.gitkeep`, `*.md`, `*.pdf`, editor folders), so no workflow change is needed.

If a chapter folder is ever renamed, add a redirect page for the old path in `.github/redirects/`
(see the existing ones) so old links keep working.

## Deployment

`.github/workflows/deploy.yml` runs on every push to `main` and on manual dispatch. One-time setup:
**Settings → Pages → Build and deployment → Source: GitHub Actions.**

To preview locally, serve the repository folder with any static server and open it under a
`/RCSD-Website/` path, or open `index.html` directly (links are relative).

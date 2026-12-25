# Chapter 24: Leviathans of the Gilded Age, website handoff (Dec 25, 2026)

This folder is the web edition of the print galley `Clark_Textbook_Vol2_Ch24_Leviathans_DRAFT150_PRINT.pdf` (34 pages, 9 figures, 81 notes), made from the manuscript of record, `Clark_Textbook_Ch24_Industry_DRAFT150.docx`. Every passage is the author's or approved by him, and no note is flagged as owed.

## Files in this folder

| File | What it is |
|---|---|
| `chapter-24.md` | Chapter 24 · *Leviathans of the Gilded Age: The Octopus, the Serpent, and the Spider’s Web, 1865–1926*. 9 figures, 81 notes, 6 questions. |
| `images/` | 9 figure files, `ch24-fig-01` … `ch24-fig-09`, JPG, 1600 px wide |
| `ch24.jpg` | Home-page card image, 1600 × 1000, cropped from Figure 24.8 (Keppler, “Next!,” *Puck*, 1904) |

- **Text:** every paragraph's opening and closing words were checked against the Word manuscript: 220 checks, none missing. Differences are typographic only (curly apostrophes). Each run-in section head (“The Legacy of Industry:”) is set as a `##` heading.
- **Epigraph:** a block quote at the top (Henry Ford, *My Life and Work*, 1922), with its note.
- **Footnotes:** `[^n]` markers, with the definitions under `## Notes`. One note sits inside the Then and Now table (the *Mobley v. Workday* cell).
- **Figures:** each follows the paragraph it illustrates: `![alt](images/…)`, then `**Figure 24.N** · caption`, then the credit in italics. In print, Figure 24.9 (the Serpents) sits inside the Sherman Act paragraph; on the web it follows that paragraph.
- **Complex Characters:** one, Andrew Carnegie, set as `### Complex Characters: Andrew Carnegie` after “The Steel Empire.” Figure 24.5 (Carnegie and Booker T. Washington at Tuskegee, 1906) belongs inside that box.
- **Then and Now:** a `##` head, then `###` subheads: “Two Industrial Revolutions” (with an eight-row comparison table), “Four Tensions,” “The New Titans of Tech,” “Public Figures Weigh In,” “Silicon Valley Comes to Washington,” “What We Know, and What We Do Not,” and “Bridge Question.” The table is a Markdown table with three columns (Question, Second Industrial Revolution, Fourth Industrial Revolution); on a phone it may need the site's horizontal-scroll table style. In print, Then and Now comes before the Questions; the Ch 23 page puts Questions first. Follow the site's convention.
- **Questions for Consideration:** six.
- **Audio:** not included. The Ch 23 page has a “Hear the chapter” player; Ch 24 audio is a separate job.

## Page
**Page name:** `chapter-24.html`, built from the `chapter-23.html` template. Unit line: “Volume II · Unit XI: West, Industry, and Labor.”

**Chapter navigation** (checked live Dec 25):
- `chapter-23.html`'s “next chapter” now points to `chapter-32.html`. Change it to `chapter-24.html`.
- Chapter 24's “previous” is `chapter-23.html`. Its “next” goes to `chapter-32.html` until Chapter 25 is live.
- Meta tags, as on Ch 23: `og:url` `https://whobelonged.com/chapter-24.html`, `og:image` `https://whobelonged.com/ch24.jpg`, `og:title` “Chapter 24 · Leviathans of the Gilded Age,” and the description “The Octopus, the Serpent, and the Spider’s Web, 1865–1926.”

## Home page (`index.html`), checked live Dec 25
1. **`V2C`:** add a card after the Chapter 23 card:
```js
{ href: 'chapter-24.html', num: '24', title: 'Leviathans of the Gilded Age', sub: 'The Octopus, the Serpent, and the Spider’s Web, 1865–1926', img: 'ch24.jpg', alt: 'Puck cartoon of Standard Oil as an octopus reaching for the White House, 1904' },
```
2. **`v2units`, Unit XI:** the live entry is
`['unit-11', 'Unit XI', 'West, Industry, and Labor', ['23'], [['24', 'Innovation and the Second Industrial Revolution', '1870–1900'], ['25', 'Labor, Politics, and Reform in the Gilded Age', '1870–1896']]]`.
Change `['23']` to `['23', '24']` and take the `'24'` entry out of the “still to come” list. Chapter 25 stays in “still to come”; its approved title is now “Fortunes and Furnaces” (subtitle “Work, Wealth, and Power in Industrial America”), so update that entry's title too.
3. **Volume II button:** live text is `Chapters 21, 22, 23, 32 and 33 so far`. Change it to `Chapters 21, 22, 23, 24, 32 and 33 so far`.

## Figure manifest

| Figure | File | Credit |
|---|---|---|
| Figure 24.1 | `ch24-fig-01.jpg` | Lewis W. Hine, National Child Labor Committee collection, Library of Congress, Prints and Photographs Division, LC-DIG-nclc-01738. Cropped for this edition. |
| Figure 24.2 | `ch24-fig-02.jpg` | Detroit Publishing Co., Library of Congress, Prints and Photographs Division, LC-DIG-det-4a10138 (right right center section). Cropped for this edition. |
| Figure 24.3 | `ch24-fig-03.jpg` | Currier & Ives, 1870. Library of Congress, Prints and Photographs Division, LC-DIG-pga-09040. Cropped for this edition. |
| Figure 24.4 | `ch24-fig-04.jpg` | Harris & Ewing Collection, Library of Congress, Prints and Photographs Division, LC-DIG-hec-16669. |
| Figure 24.5 | `ch24-fig-05.jpg` | Frances Benjamin Johnston, Library of Congress, Prints and Photographs Division, LC-DIG-ds-17428. Cropped for this edition. |
| Figure 24.6 | `ch24-fig-06.jpg` | Museum of the City of New York, Prints and Photographs Collection, X2010.11.2648. File from Wikimedia Commons, public domain in the United States. Cropped to the photograph’s edge for this edition. |
| Figure 24.7 | `ch24-fig-07.jpg` | Napoleon Sarony; Bain News Service, Library of Congress, Prints and Photographs Division, LC-DIG-ggbain-04851. Cropped and cleaned for this edition. |
| Figure 24.8 | `ch24-fig-08.jpg` | Udo J. Keppler, *Puck* centerfold, J. Ottmann Lith. Co., 1904. Library of Congress, Prints and Photographs Division, LC-DIG-ppmsca-25884. The two facing pages are joined for this edition; the binding hides a few letters of the tank’s lettering. |
| Figure 24.9 | `ch24-fig-09.jpg` | Frank A. Nankivell, *Puck* cover, 1906. Library of Congress, Prints and Photographs Division, LC-DIG-ppmsca-26061. Cropped to the drawing for this edition. |

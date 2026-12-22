# Reading Notes

Notes on software engineering books, rewritten in my own words with diagrams and small interactive charts.

**Live site:** https://kaungmyathan2222.github.io/reading-notes/

| Book | Notes | Progress |
|---|---|---|
| *Software Engineering at Google*, Winters, Manshreck & Wright (2020) | [`swe-at-google/`](swe-at-google/) | ✅ 26 / 26 chapters |
| *Designing Data-Intensive Applications*, Martin Kleppmann (2017) | [`ddia/`](ddia/) | ✅ 12 / 12 chapters, each with an "Explain like I'm 5" box, plus a 24-puzzle appendix |
| *Staff Engineer*, Will Larson (2021) | [`staff-engineer/`](staff-engineer/) | ✅ All parts + 14 stories, with "Explain like I'm 5" boxes |
| *Database Internals*, Alex Petrov (2019) | [`database-internals/`](database-internals/) | ✅ 14 / 14 chapters, with "Explain like I'm 5" boxes |

## Structure

```
index.html              ← bookshelf home page
swe-at-google/index.html
ddia/index.html
database-internals/index.html
staff-engineer/index.html
```

Every page is a single self-contained HTML file: no build step, no external libraries, light and dark mode, and it works on mobile.

## Publish with GitHub Pages

1. Push this folder to a public repo named `reading-notes`.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. The site goes live at `https://kaungmyathan2222.github.io/reading-notes/`.

## Credit

All ideas come from the books' authors. These notes are a personal study aid, not a replacement. *Software Engineering at Google* is free to read at [abseil.io/resources/swe-book](https://abseil.io/resources/swe-book) (CC BY-NC-ND 4.0). Diagrams are my own; no original book illustrations are included. Please don't add copies of the books to this repo.

# Reading Notes

Notes on software engineering books, rewritten in my own words with diagrams and small interactive charts.

**Live site:** https://kaungmyathan2222.github.io/reading-notes/

| Book | Notes | Progress |
|---|---|---|
| *Software Engineering at Google*, Winters, Manshreck & Wright (2020) | [`swe-at-google/`](swe-at-google/) | ✅ 26 / 26 chapters |
| *Designing Data-Intensive Applications*, Martin Kleppmann (2017) | [`ddia/`](ddia/) | ✅ 12 / 12 chapters, each with an "Explain like I'm 5" box, plus a 24-puzzle appendix |
| *Staff Engineer*, Will Larson (2021) | [`staff-engineer/`](staff-engineer/) | ✅ All parts + 14 stories, with "Explain like I'm 5" boxes |
| *Database Internals*, Alex Petrov (2019) | [`database-internals/`](database-internals/) | ✅ 14 / 14 chapters, with "Explain like I'm 5" boxes |
| *Understanding Distributed Systems*, Roberto Vitillo (2021) | [`understanding-distributed-systems/`](understanding-distributed-systems/) | ✅ 22 / 22 chapters, with "Explain like I'm 5" boxes |
| *Building Microservices* (2nd ed.), Sam Newman (2021) | [`building-microservices/`](building-microservices/) | ✅ 16 / 16 chapters, with "Explain like I'm 5" boxes |
| *Monolith to Microservices*, Sam Newman (2019) | [`monolith-to-microservices/`](monolith-to-microservices/) | ✅ 6 / 6 chapters, with "Explain like I'm 5" boxes |
| *Microservices Patterns*, Chris Richardson (2018) | [`microservices-patterns/`](microservices-patterns/) | ✅ 13 / 13 chapters, with "Explain like I'm 5" boxes |
| *Fundamentals of Software Architecture*, Richards & Ford (2020) | [`fundamentals-of-software-architecture/`](fundamentals-of-software-architecture/) | ✅ 24 / 24 chapters, with the book's own style scorecards |
| *Software Architecture: The Hard Parts*, Ford, Richards, Sadalage & Dehghani (2021) | [`software-architecture-hard-parts/`](software-architecture-hard-parts/) | ✅ 15 / 15 chapters, with "Explain like I'm 5" boxes |
| *Systems Performance* (2nd ed.), Brendan Gregg (2020) | [`systems-performance/`](systems-performance/) | ✅ 16 / 16 chapters, with "Explain like I'm 5" boxes |
| *Site Reliability Engineering* (2nd ed.), Beyer, Jones, Leng, Huska, Petoff & Murphy (2026) | [`site-reliability-engineering/`](site-reliability-engineering/) | ✅ 23 / 23 chapters + appendices A–G |
| *Streaming Systems*, Akidau, Chernyak & Lax (2018) | [`streaming-systems/`](streaming-systems/) | ✅ 10 / 10 chapters, with "Explain like I'm 5" boxes |

## Structure

```
index.html              ← bookshelf home page
swe-at-google/index.html
ddia/index.html
database-internals/index.html
understanding-distributed-systems/index.html
building-microservices/index.html
monolith-to-microservices/index.html
microservices-patterns/index.html
fundamentals-of-software-architecture/index.html
software-architecture-hard-parts/index.html
systems-performance/index.html
site-reliability-engineering/index.html
streaming-systems/index.html
staff-engineer/index.html
```

Every page is a single self-contained HTML file: no build step, no external libraries, light and dark mode, and it works on mobile.

## Publish with GitHub Pages

1. Push this folder to a public repo named `reading-notes`.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. The site goes live at `https://kaungmyathan2222.github.io/reading-notes/`.

## Credit

All ideas come from the books' authors. These notes are a personal study aid, not a replacement. *Software Engineering at Google* is free to read at [abseil.io/resources/swe-book](https://abseil.io/resources/swe-book) (CC BY-NC-ND 4.0). Diagrams are my own; no original book illustrations are included. Please don't add copies of the books to this repo.

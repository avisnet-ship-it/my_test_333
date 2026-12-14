```text
Developed-by: Sena JG <senajg@senajg.com>

(Sena JG is a Systems Architect, Information Technology Professional, Information and Communications Technology Professional, Computer Science Graduate, Web Designer, Webmaster, DevOps Engineer, Systems Analyst, and Computer Graphics and 3D Systems Developer)
Developer of the world's first 3D CASE tool
(Sena JG é Arquiteto de Sistemas, Profissional de Tecnologia da Informação, Profissional de Tecnologia da Informação e Comunicação, Graduado em Ciência da Computação, Web Designer, Webmaster, Engenheiro DevOps, Analista de Sistemas e Desenvolvedor de Sistemas de Computação Gráfica e em 3D)
Desenvolvedor da primeira ferramenta CASE 3D do mundo

Co-developed-by: Anthropic Claude Opus 5.5 <noreply@anthropic.com>
```

Sena JG is a professional, practicing Information Technology Analyst and a Computer Scientist by training, as well as a writer on Science, Philosophy and the Arts, and a visionary author who described, decades in advance, much that was only later discovered, invented or conjectured.

> **Read this first: [`IMPORTANT.md`](/IMPORTANT.md).** These are the author's unbreakable guidelines. In Portuguese: [`IMPORTANTE.md`](/IMPORTANTE.md).

# my_test_333 — the test lab, at lab.senajg.com.br

**English** · [Português](/LEIAME.md)

1. Experimental versions of the author's websites, published at <https://lab.senajg.com.br/> since SenaJG-rev.47, of 2026-10-29.
   1. Before that, the lab was at senajg.com.br/my_test_333/.
2. The lab's home page (`index.html`) is the menu with the links to the tests.
   1. At the top, the "Leia-me / Read me" button opens, in the page itself, the panel with the links to every meta file (`.md`, `.html` and `.txt`) of the four repositories, by family, and the profile buttons with the flags of the Amazon stores (SenaJG-rev.83, the author's request of 2026-12-02). The panel is written by the private repository's `tools/gen_painel_lab.py`.
3. Each test is in a folder with an abbreviation, in the table "The tests", further below.

## The SenaJG ecosystem

The four repositories, in the official order:

| Order | Name | Website | Official name on GitHub | What it is |
|---|---|---|---|---|
| 1 | senajg.com | https://senajg.com/ | `senajg.com` | The author's international website, in English, with a page in Italian. |
| 2 | senajg.com.br | https://senajg.com.br/ | `avisnet-ship-it.github.io` | The author's website in Portuguese. |
| 3 | privado | (no website) | `privado` | The project's memory and the programs that build the two websites. It is private. |
| 4 | Lab | https://lab.senajg.com.br/ | `my_test_333` | The previews that the author approves before anything goes live. |

## The tests

| Folder | Effect |
|---|---|
| `nbc/` | Nebula in CSS (without JavaScript) |
| `bgc/` | Galactic Bubbles in Canvas |
| `cec/` | Starry Sky in Canvas |
| `cmp/` | Complete Cosmos: stars + comets + galactic bubbles |
| `cri/` | O Cristo Cósmico (pt) with stars and comets ×7, without bubbles |
| `cri-en/` | The Cosmic Christ (en), the same |
| `rev131/` | Proposal: the 3D gold frame on the About pages. The 22 pages of the two websites, with the new frame of the author's photo on the 3 About pages ("Sobre o autor", "About the author" and "Chi è l'autore"): a gold ring with an S profile (a concave rise, a convex plateau, a concave descent; nothing straight), with studio light computed pixel by pixel, in the same place and with the same width as the previous frame. Approved by the author on 2026-12-09 and live since rev.131, still in v5.0.0. |
| `rev123/` | Proposal: the About the author link below Sena JG, on every page. The 22 pages of the two websites, all with the link to the About page ("Sobre o autor", "About the author" and "Chi è l'autore"), in the empty space below "Sena JG", without pushing anything. On the home page and on Everyday (Cotidiano), the website's golden chip, below the title; on the book, trailer and About pages, the bottom line of the "Sena JG" block, in the style of the contact line. On the phone, on the home page and on Everyday, the chip is centered below the title, and the rest moves down by its height. |
| `rev121/` | Proposal: the About page, with the music. The 22 pages of the two websites, with three new ones: "Sobre o autor" (senajg.com.br/sobre/), "About the author" (senajg.com/about/) and "Chi è l'autore" (senajg.com/chi-sono/). On each one, the author's text in the page's language, the round photo with the golden frame and the music "Jesu, Joy of Man's Desiring" (Bach, BWV 147), in a public-domain recording, with the gold disc to play and pause and the timeline, which also leads to any point of the music. The music tries to play when the page opens; if the browser refuses the sound, it starts on the first click, tap or key on the page. |
| `rev117/` | Proposal: the watch page of each trailer, the theater. The 19 pages of the two websites, with two new ones: the watch page of the trailer of *O Cristo Cósmico*, in Portuguese, and that of *The Cosmic Christ*, in English. On each one, the YouTube player loads with the page, at the largest size that fits the screen, inside a gold frame with the light of the book cover, and starts playing as soon as the browser allows it; below it, the Amazon buttons. On the page of each book, the trailer cover stays as it is and leads to the watch page. This is what Google asks for to index the video ("A watch page's main purpose is to show users a single video."). |
| `rev106b/` | Proposal: `rev106` with the 3D metal buttons. The same 17 pages as `rev106` (the English page of *How does The Reality work?* in three columns and the framed photo on *The Solution*), now with the metal buttons spinning in 3D: the metal program and its landscapes go inside the preview, because the browser only lets 3D use images from the same address. In `rev106`, the buttons stayed the original, flat ones |
| `rev106/` | Proposal: the English page of *How does The Reality work?* in three columns, and the framed photo on *The Solution*. The 17 pages of the two websites, with the English page of the book in the model of the Italian one (three columns: the questions on the left; the cover, the JGS video, the book and the buttons in the center; "Discover" on the right), with the English texts already online and three new sentences translated from the Portuguese page (the titles of the left and right columns and the closing sentence); and the author's round photo, with the golden frame of the oval image, in the series card of the two pages of *The Solution to Everything in Life*, between the Amazon buttons and "By Sena JG (Author)." |
| `rev85/` | Proposal: the metal buttons with a single drawing per page. The 17 pages of the two websites, with the metal of the buttons made in a single 3D drawing (one WebGL context) per page, not one per button: the program is prepared once, and the landscape and the photos go to the graphics card once per style; each button shows its metal in a regular canvas, copied from the shared drawing at every frame. The look is the same as today. Every page has the speed meter of `rev78b/` (the result shows after 20 s, with a copy button); with `?metal=hoje` in the address, the same page runs today's metal, for comparison |
| `rev84/` | Proposal: the author's photos and the JGS video. The 17 pages of the two websites, with the miniature of the JGS logo video under the card of *How does The Reality work?* on the home page; the full-size video under the cover on the book's page, and the author's square photo at its end; the round photo at the end of *The Cosmic Christ*; the photo with his wife on *The Barn*, in the passage about the author. Each photo leads to the author's page on Amazon, in the page's language. The video loads last, muted, looping, and does not load for Google's robot |
| `gh-leiame/` | Test: does GitHub recognize `LEIAME.md` as a folder's readme? `so-leiame/` has only a `LEIAME.md`, and `so-readme/` only a `README.md`, the control. The answer of GitHub's API on 2026-12-02: no (rev.84) |
| `rev82b/` | The websites' lists, numbered (proposal): the same 17 pages as `rev82/`, with only the 17 bulleted lists, on 10 pages, numbered, with the number in the highlight color of each book; the texts and the order do not change, and the one-item lists stay as they were. The guide `rev82b/listas/` opens the before and the after of each page. |
| `rev82/` | The websites' lists, as they are today: the 17 pages of the two websites, identical to the live ones on 2026-11-26, without any change, and the guide `rev82/listas/`, with the 12 pages that have visible lists, which may change with rule 16 (numbered lists). |
| `rev78b/` | Preview of the light metal: the 17 pages of the two websites, with the landscape reflected by the buttons read from one image per style (the `assets/cena-*.webp`, in `_novos/`), and not computed on the fly; with the meter of `rev77/` (approved and published in rev.78) |
| `rev78/` | Test of the preparation of the metal program, 2nd round: like `rev77b/`, in three versions (the reflection scenery read from an image; the same without the noise of the steel scratches; today's), with a button to copy |
| `rev77b/` | Test of the preparation of the metal program: without buttons, it prepares the program of the metal buttons in four versions, one at a time (today's; without the 13 repetitions of the reflection; with the repetitions, without the photos; with the photos read at a fixed level), and shows how long each one takes, with a button to copy |
| `rev77/` | Speed measurement: the 17 pages of the two websites, identical to the live ones, with a meter that shows, 20 s after opening, the freezes, the longest pause of the screen, the frames per second, the time without responding, when the metal was ready and the graphics card, with a button to copy; switches `?metal=0`, `?fundo=0` (the sky or the bubbles), `?blur=0` and `?d=` (the stars) |
| `rev68h/` | Preview of rev.68, version H: rev68g with the fourth bubble-universe image in the rotation of the three Reality pages (approved and published in rev.68) |
| `rev68g/` | Preview of rev.68, version G: the trailer line on the card of O Cristo Cósmico on the main pages and the title "Veja o pequeno Trailer e entenda o Livro" / "Watch the short Trailer and understand the Book" (approved and published in rev.68) |
| `rev68f/` | Preview of rev.68, version F: rev68e with more space above the cover and more light upwards, the aura also at the top |
| `rev68e/` | Preview of rev.68, version E: rev68d with the video called a trailer and the light of the cover in proportion to its size |
| `rev68d/` | Preview of rev.68, version D: rev68c with the video at half the size and the book cover with the same light as the video |
| `rev68c/` | Preview of rev.68, version C: rev68b without the link to YouTube, with the light around the whole frame, the frame at half the width on the computer, "Veja o pequeno trecho e entenda o livro" and "Sinopse do Livro" |
| `rev68b/` | Preview of rev.68, version B (crossed): the video between the cover and the Description, with the title, the light of the cover and the caption from another session's proposal, and the facade of rev68 |
| `rev68/` | Preview of rev.68: the book's video (YouTube, with a facade) right below the buy buttons at the top of the two Christ pages |
| `rev67/` | Preview of rev.67: the 16 pages and the new Italian page of How does The Reality work? (at rev67/en/come-funziona-la-realta/), with the three-language selector on the three pages of that book |
| `rev66d/` | Preview of rev.66, version D: rev66b with, on the two Reality pages, the bubble universes taking turns at 75% (normal blend, one change every 3 s) and the matrix of blue metal cubes on top; on the Portuguese page, the left column with the same translucent panel as the right one |
| `rev66b/` | Preview of rev.66, version B: rev66 with the top band of the two Reality pages at the same width (1152 px), margins and line height |
| `rev66c/` | Preview of rev.66, version C (the author's idea): rev66 with the language selector in the middle of the top band of the two Reality pages |
| `rev66/` | Preview of rev.66: the language selector with the same style on the 16 pages (the same font, weight, height and margins; the colors of each page), fully navigable inside the lab |
| `idiomas-c/` | Language selector, version C (the author's idea): the rev64b preview with each button as tall as the flags, the background only between them, behind the name |
| `idiomas-a/` | Language selector, version A: the rev64b preview with only the 4 flags, without a capsule, and a golden stroke on the language of the page |
| `idiomas-b/` | Language selector, version B: the rev64b preview with the selector in a single bar split in two, the language of the page filled in |
| `rev64b/` | Preview of rev.64: the contact on the same line as the subtitle and, in the four books of the series Ganhe Dinheiro / Make Money, without the series line below the author (the 8 pages of each website) |
| `rev64/` | Preview of rev.64: the metal without freezing the page (it starts after the page loads and waits for the graphics card without freezing); the three measurement pages, with the same meter |
| `rev63/` | Measurement of the freeze of the metal buttons: three pages of senajg.com.br with a meter that shows, 20 s after opening, the times of each stage of the metal |
| `rev62/` | Preview of rev.62: the contact email below the "Sena JG" at the top and in the author's data (the 8 pages of senajg.com.br and, in `rev62/en/`, the 8 of senajg.com) |
| `rev61/` | Preview of rev.61: the metal buttons only with a graphics card; without one (as in the live test of Search Console), the flat buttons from before (the 8 pages of senajg.com.br) |

## How the lab works

1. The pages have `noindex` and do not appear on Google.
2. In the background tests, the content is the original home page, and only the background changes.
   1. They are generated by `tools/gen_testes.py` (private repository).
3. The `revNN/` previews are copies of the websites, built for the author to test before approving.
   1. How to build one is in `docs/runbook.md`, in the private repository.
4. The previews from before v4.0.0 (`rev39/`, `links/`, `autor-a/`, `autor-b/`, `rev51/` and `senajg-com/`) were removed in SenaJG-rev.69 (2026-11-15), by the author's decision.
   1. Their history is still in the Git of this repository.
5. The addresses of what comes from the website (images, icons and programs from `/assets/`, the book pages) are complete, `https://senajg.com.br/...`, because the root of lab.senajg.com.br is the lab's.
   1. The adjustment is made by `tools/lab_enderecos.py` (private repository).
   2. The links between the pages of a preview stay inside the lab.
6. Density of the celestial bodies: 2.75× by default; adjust it with `?d=1` (original), `?d=2.5`, `?d=3`... in the URL.

## Version

1. This lab follows version **v5.2.10** (SenaJG-rev.154) of the website, of 2026-12-14.
2. The version process (tags, branches and Releases) is in `VERSIONING.md`, in the project's private repository, `avisnet-ship-it/privado`.
3. The AI agent files here remind the agents to read it before acting.

## Files

1. **The guidelines:** `IMPORTANT.md`, `IMPORTANT.txt` and `IMPORTANT.html`, in English; `IMPORTANTE.md`, `IMPORTANTE.txt` and `IMPORTANTE.html`, in Portuguese.
2. **This readme:**
   1. `README.md`: in English, the canonical text for writing; every change starts here.
   2. `README.txt`: extracted from `README.md`.
   3. `README.html`: the page for visitors, made from `README.md`. Like the other pages of the lab, it has `noindex`; the lab has no sitemap.
   4. The Portuguese version: [`LEIAME.md`](/LEIAME.md), [`LEIAME.txt`](/LEIAME.txt) and [`LEIAME.html`](/LEIAME.html).
   5. The names follow the market standard: `README.<language>.md`, with the BCP 47 language code, without the region.
   6. Every file is in UTF-8.
3. **The AI agent files,** with the instructions for the agents, pointing to the private repository, each one with its `.txt` and its `.html`: `AGENTS.md`, the main one, and its identical copies `CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md`; the continuation, `AGENTS.continuation.md`; and the mirrors in Portuguese, `AGENTS-PORTUGUESE.md`, `CLAUDE-PORTUGUESE.md`, `GEMINI-PORTUGUESE.md`, `.github/copilot-instructions-portuguese.md` and `AGENTS-PORTUGUESE.continuation.md`.
4. **The author's profile:** `PROFILE.md` (English) and `PORTFÓLIO-(PROFILE).md` (Portuguese), each with the `.txt` and the `.html`, without indexing, like every page of the lab.
5. `CNAME`: the lab's domain (`lab.senajg.com.br`).
6. `index.html`: the home page, the menu with the links to the tests.

**English** · [Português](/LEIAME.md)

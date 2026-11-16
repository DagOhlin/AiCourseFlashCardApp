# CLAUDE.md

Notes for AI sessions working on this repo. README.md explains how the app works for its users (course/deck/material formats, the split tool, the `show` flag); read it first. This file records how the owner wants things done, plus useful things learned along the way.

**Keep this file up to date. It is your memory between sessions.** Update it in the same session, without being asked, whenever:
- the owner states a new preference or corrects how something should be done (add or change the rule here)
- you learn something non-obvious that would save a future session time (a pitfall, a tool quirk, a workflow that worked)
- the project changes in a way that makes something here wrong (new course, new tool, renamed files): fix or remove the stale part
- you finish a piece of work: add a line to the **Log** at the bottom (date, what was done, what's next)

Keep it short and current. Edit existing sections rather than piling on. When you commit other work, include changes to this file in the commit.

## Project in one paragraph

A local flashcard app (`start.py`, Python stdlib only, plus `web/`). Courses are in `courses.json`, decks are in `decks/*.json`, and the PDFs cards link to are listed in `materials.json`. Progress is kept in `data/` (gitignored, never touch it). Two courses: **DV2618 Applied AI** (`dv2618`, lectures L1–L10 + past exams, in `lectures/` and `exams/`) and **Multiprocessor Programming** (`mpp`, DV2597/DV2606, in `multiprocessor/`).

## Workflow rules

- **Commit only when the user says so.** Finish the work, verify it, then ask. Commit straight to `main` (no branches/PRs so far). Never push unless asked.
- **Never delete the user's files.** Move them aside instead (e.g. the 4-up originals went to a subfolder rather than being removed).
- **Don't change card or deck ids** once committed: progress is keyed on them.
- **Keep setup and security proportionate.** It's a personal flashcard site: no enterprise layers (e.g. Cloudflare Access). The owner wants one bookmarkable URL that works on any device with no repeat steps.
- **Server/Docker:** `compose.yaml` runs the app (`--host 0.0.0.0 --lan --share-port 8766`, key from `SHARE_KEY`) plus cloudflared. The tunnel must point at **8766** (key-protected `LanHandler`), never 8765 (`Handler` trusts everyone as the owner). The repo is mounted read-only, `./data` read-write. Test Docker changes in a scratch copy (`git ls-files -co --exclude-standard | rsync --files-from=-`) so the real `data/` isn't touched; reach 8766 with `docker run --rm --network clone_default busybox wget …`.
- Run the app with the `flashcards` preview config (`.claude/launch.json`, port 8765). Restart it after changing `start.py`; deck/material JSON changes only need a page reload.
- When testing in the browser, **don't rate cards**. Ratings write to the user's real progress. Flip with Enter, leave with Escape.

## New lecture slides (Multiprocessor Programming)

The teacher hands out PDFs with **4 slides per page** (`*_4p.pdf`).
1. The user puts them in `multiprocessor/lectures/4p-originals/` (gitignored). Sometimes they drop them straight into `multiprocessor/lectures/` instead: move them into `4p-originals/` first.
2. Split: `pip install pypdf` (a scratch venv is fine), then `python3 tools/split_nup.py multiprocessor/lectures/4p-originals/*_4p.pdf`. This writes `Name.pdf` into `multiprocessor/lectures/`. It crops on each slide's clipping rectangle without re-rendering anything, and skips empty cells on the last page. Check that the slide counts look right.
3. Add each split PDF to `materials.json` with an id like `MPP-F4-<TOPIC>` (ids must be unique across courses) and a short label like `F4 Topic`.

## Making decks: how the owner wants them

- **One deck per lecture (F1, F2, …)**, covering *every* PDF of that lecture. Deck id `mpp-fN`, card ids `mpp-fN-001…`, `"group": "Lectures"`, `"order": N`, `"course": "mpp"`.
- **Thorough.** Cover everything exam-relevant on the slides, ~40–50 cards per lecture. Skip course-admin slides (schedule, lab logistics, exam points).
- **Answers are fairly long (~800–1000 characters) with examples**: worked numbers, small code snippets (C/Pthreads/MPI), tables, analogies. Include exercise-style cards too (calculations, "which X fits this situation", "find all dependencies in…").
- **Figures: don't draw ASCII art.** If a slide's picture explains the answer, mark that source `"show": true`. The slide then opens next to the answer by itself. Describe patterns in words if needed.
- **Read every slide as an image, not just `pdftotext`.** Many slides are pictures of text, or diagrams whose text extraction is garbled (formulas, figures). Render with `pdftoppm -r 190 -png` and paste them 2×2 into one image with Pillow (a 4-up grid of ~987×555 slides stays readable and cuts the number of image reads by 4); zoom into dense figures at `-r 400`.
- **Check the facts against the slides.** When a slide has a mistake (off-by-one, missing argument, a misleading graph edge), say so in the card. When you add something that goes beyond the slides, make that clear.
- `sources[].page` is the page number in the **split** PDF (= slide number).
- A good way to build a deck is a small Python script in the scratchpad that writes the JSON (`json.dump(..., indent=2, ensure_ascii=False)`). It avoids escaping trouble in long markdown.

## Verifying a deck

- `GET /api/state` must return no `errors`, and the deck must have the expected card count.
- Render every card with `window.renderMarkdown` in the page and check that no raw `**`, backticks or `|---` leak outside code blocks (`void **` inside code is a false positive).
- Check that every `page` is ≤ the PDF's page count, and spot-check that the `show` pages are the right slides (e.g. pdf.js `getTextContent` of the page title). In the page: `await import('/vendor/pdfjs/pdf.min.mjs')`, PDFs are served at `/files/<file>`, and `/api/state` returns `materials` as an object keyed by doc id. Image-only slides return no text; check those by eye.
- The browser pane is often hidden: pdf.js page *rendering* can stall there, but DOM/JS checks still work. Set a desktop viewport (≥1001 px) to test auto-open, and reset it afterwards.

## Log

Newest last. One or two lines per entry: what was done, and what's next.

- 2026-11-06: added the `mpp` course, the split tool, the `show` auto-open feature, and decks F1 (41 cards), F2 (47), F3 (49). Next: F4 when its slides arrive (week 46: performance analysis, R&R Chap 4; F5 principles for parallel algorithm design).
- 2026-11-06: Docker + Cloudflare tunnel setup (`compose.yaml`, `Dockerfile`, `.env.example`, `data/.gitkeep`), new `start.py` flags `--host`, `--share-port`, `--public-url`, env `SHARE_KEY`, `Secure` cookie over HTTPS. Tested locally with a dummy token; not yet run against a real tunnel.
- 2026-11-12: split F4 (39 slides) and F5 (55 slides), added `MPP-F4-PERF` and `MPP-F5-DESIGN`, decks F4 (41 cards, performance analysis) and F5 (51 cards, parallel algorithm design). Slide errors flagged in cards: F4 s9 SPEC name, F5 s13/14 missing 9834, F5 s29 D indices. Next: F6 when its slides arrive (data decomposition, per F5 slide 24).
- 2026-11-16: split F6 (47 slides, Dense Matrix Algorithms Ch. 8) and F7 (62 slides, Architecture part 2: coherence, consistency, interconnects), added `MPP-F6-DENSE` and `MPP-F7-ARCH2`, decks F6 (40 cards) and F7 (54 cards). Slide issues flagged in cards: F6 s15 reduction "along the columns" (it is within each process row), s36 title says block but content is cyclic, s7 n−1 vs m−1; F7 s28 "didn't even get the message", s42 question marks vs s55 table, s55 Omega cost p/2 vs s44 p log p, s62 E-cube captions (010→110) don't match the arrows (010→011→111). Next: F8 when its slides arrive.

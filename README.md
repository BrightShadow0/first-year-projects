# first-year-projects — six live panels

A one-page demo: six beginner coding projects, each rebuilt as a small working panel in the browser. Every panel pairs a **live build view** with an **editable spec** beside it, and changing the spec redraws the build.

The project list comes from the YouTube short **"Top 5 Beginner Coding Projects You Must Build in First Year"** by **Cookie Coder** (`youtube.com/shorts/Lc-P4SeUsCA`). The short lists eleven mini-projects; six are built here. The heavy, backend-shaped ones are left out on purpose (see *What is not here*).

## Panels

| # | Panel | Build view | What you can edit |
|---|-------|-----------|-------------------|
| 01 | Word Processor | A page that renders as you type | A markup document (`#` heading, `-` bullet, `**bold**`, `_italic_`, `` `code` ``) |
| 02 | Code Editor | Editor with line numbers, file tabs, a language picker and an output console | Python, JavaScript, C, C++ or Java source; the tokenizer re-colours it live and Run executes it on a public sandbox |
| 03 | Expense Tracker | Animated bar chart + donut, total, average | One `category: amount` record per line |
| 04 | Chatbot | Chat window with typing indicator | `pattern => reply` rules, first match wins, `*` wildcard |
| 05 | Web Scraper | Sample page on the left, extracted table on the right | `field => CSS selector` mapping |
| 06 | Resume Builder | A4-style preview that reflows | `key: value` fields (name, role, theme, density, skills, highlights) |

## Layout controls

Every panel has the same two buttons in the same place:

- **Side** (default) — editor and spec on the left, build view on the right. The build keeps updating while you type.
- **Full** — the panel fills the window, keeping the side arrangement. The button turns into **Exit**, and `Esc` also leaves.

## What is real, what is a simplification

Real, running code:

- the markup parser, the JavaScript tokenizer, the record parser, the rule matcher, the selector mapping and the key/value parser — all of them parse what you type in the box;
- the charts are drawn from your numbers, not a picture;
- the scraper runs `querySelectorAll` against a bundled sample page with the browser's own DOM parser (the same job Beautiful Soup does on a server);
- the chatbot answers with the rules in the editor;
- the code editor really runs your program: Run sends the source and the stdin box to a public sandbox, and the console prints stdout, stderr and the exit code exactly as they come back.

Simplified on purpose:

- **No backend, no database, no PHP, no MySQL.** The page is a single static file. The original projects in the video were server apps (PHP + MySQL resume builder, Python + Beautiful Soup scraper); here each one is reimplemented in the browser so the demo can run on GitHub Pages with nothing installed.
- **The code editor runs on someone else's computer.** Run posts the buffer and stdin to `wandbox.org`, a free public sandbox, and prints what it returns. Nothing is executed in the page itself, runs take roughly 5-15 seconds, and if the sandbox refuses or times out the console says so in plain words instead of inventing a result.
- **The scraper does not touch the network.** It parses a sample page bundled into the file, so nothing can be broken by a site changing its HTML.
- **The resume builder previews layout only.** No PDF export, no accounts, no saved records.
- **The word processor keeps no files.** Reload and your document is gone.

## Not built here

From the same short's list: the Amazon/Flipkart clone with a payment gateway, the Stack Overflow clone, the matrimonial website, and the price-comparison site. They need accounts, payments, or live scraping, which a static demo page should not fake.

## Run it

Open `index.html`. That is the whole site.

## What is in this repo

- `index.html` — the entire site in one file: CSS and JavaScript are inlined, so there is no build step, no dependency and nothing to install. This is the file GitHub Pages serves.
- `README.md` — this file.

The page is deliberately one file so it can be uploaded and served as-is. The readable sources used to build it (one JavaScript file per panel, a stylesheet, a build script and a jsdom smoke test) live outside this repo; the built file is what runs.

Built as a static demo. Nothing on the page sends data anywhere, except the code editor's Run button, which sends the code you wrote to the public sandbox to be run.

# Agent notes — yhkcyber.github.io

Personal link page for Yegor H. Kryvenka (GitHub Pages, served from `main`).

## Conventions

- Single file: `index.html` holds all HTML, CSS and JS. No build step, no dependencies beyond Google Fonts (Geist Mono for body text, Geist Pixel for the name, counter and headings; Geist Pixel has one weight, so those stay at 400).
- Keep it simple and fast: dark terminal aesthetic, one accent color (`--acc: #6ee4a5`), no images, no frameworks.
- Content lives in two places in `index.html`: the static `whoami` block in `<body>` and the `help` markup in `<noscript id="help-src">` (help no longer runs on load; the "Dig Deeper" button beside the LinkedIn CTA runs it, and no-JS visitors see the noscript copy), and the `PROJECTS`, `WRITEUPS`, `COMPETITIONS`, `LINKS` arrays at the top of the `<script>`. Edit data there rather than adding markup.
- `/resume` is a redirect page (`resume/index.html`) pointing at the newest PDF in `resume/`. New resume = add the PDF, update the filename in that page.
- `/resume` is kept out of search: `robots.txt` disallows it and the redirect page carries `<meta name="robots" content="noindex">`. Keep both when changing resume files — the URL stays public and shareable, it's just not crawled.
- LinkedIn (`https://www.linkedin.com/in/yegorkryvenka`) is the primary call to action; everything else is secondary.
- Facts on the page come from Yegor's resume — don't invent roles, dates or numbers. Unknown facts go in as a visibly marked `[TODO: …]` line, which renders red, so they get noticed before shipping.
- Preview locally with `python3 -m http.server 8000`. Deploy is just `git push` to `main`.

## Handoff Notes

- 2026-10-01: `projects` holds two real builds, newest first: `tidalrpc` (native macOS rewrite of rxri/tidalRPC, https://github.com/YHKCyber/tidalrpc — the copy credits the original Electron app and its author on purpose; keep that attribution, and its benchmark numbers are from the repo README, measured on one machine) and `bastion` (Raspberry Pi bastion host home lab, written from Yegor's draft write-up `WriteupServerUpgradingProject.docx`, not in the repo). Work-experience bullets and club leadership are NOT projects and must not go back into `PROJECTS`. The public description deliberately omits the bastion's SSH port and internal LAN addresses. The "full write-up coming" line is driven by a project's `writeupSoon: true` flag (only `bastion` has it).
- Working clone lives at `~/Developer/YHKCyber.github.io` (moved out of iCloud-synced `~/Documents` on 2026-09-29 after iCloud evicted files and corrupted refs); don't work from the old `~/Documents/GitHub` copy.
- `ctf` shows wins only (Blue Team Con Last Minute CTF 2026 1st of ~60, PICMC Cyber Challenge 2026 1st, MAGIC CTF 18 2025 1st — two separate competitions, Boilerstorm 2026 2nd, Hack K-State CaTF 2026 2nd, Lockheed Martin CyberQuest 2nd, VelocityX 2025 3rd, plus NCL Spring 2026 team game 100th percentile and Fall 2026 individual game 98th percentile, each with its own scouting-report link `ncl` / `ncl-individual`) — no team/leadership rows; the site is deliberately less recruiter-tailored than the resume. Counter is `data-count="7"` (podium rows only).
- `/resume` points at the September 2026 v6 PDF (`resume/Yegor-Kryvenka-Resume-2026-09-v6.pdf`); older versions are removed on each swap.
- Yegor is deliberately withholding one project from the site for now (it appears on his resume only). Do not add it to `PROJECTS` or mention it in copy, notes or commit messages unless he says so.
- Backburner (Yegor's call, not on the site): a RaptorHacks entry. The v4 resume now states the role — "Co-organized and hosted RaptorHacks 2026, an intercollegiate hackathon at Montgomery College, building a real-time project submission and judging platform while coordinating a panel of judges, faculty, and an FDA guest speaker across tracks including dedicated cybersecurity penetration testing." Site: https://raptorhacks.com. Add to `PROJECTS` only if he asks.
- `WRITEUPS` is empty; the `writeups` command says the bastion write-up is first up and links to the project. When the polished write-up exists, host it (e.g. `writeups/bastion.html` or a PDF) and add `{ slug: 'bastion', title, date, url, tags }`.
- The terminal has a tiny filesystem: `~` holds `projects/`, `writeups/`, `links/`. `cd`, `pwd`, `ls` and `cat` resolve paths against the working directory (`..`, `~`, `/home/yegor` work; you can't go above `~`), and the prompt shows it. Chips use `~/` paths so they work from any directory. `cowsay` is a hidden easter egg (not in help or tab completion).
- Tab completion and ↑/↓ history still work in the prompt but are no longer advertised in the help text (Yegor asked for the hint removed).
- LinkedIn profile (linkedin.com/in/yegorkryvenka) is auth-walled from this machine; content comes from the resume and the write-up.

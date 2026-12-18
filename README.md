## Jeonghoon Bang

Computer engineering student in Busan, South Korea. I work from the bottom of the
stack upward — CPU architecture, x86-64, compilers, and hardware security.

[ORCID 0009-0009-0896-3833](https://orcid.org/0009-0009-0896-3833) · [regx64.github.io](https://regx64.github.io)

### Research

**Korean Dubeolsik Acoustic Side-Channel Attack (KDAA)** — *in progress*
Recovering keystrokes from keyboard audio on the Korean Dubeolsik layout. Existing
acoustic side-channel work targets English QWERTY, where one keystroke maps to one
character. Dubeolsik breaks that assumption: two jamo share a physical key, and
initial, medial, and final consonants compose into a single syllable. I handle the
acoustic front end — log-mel input, CNN classification over 38 classes, special-key
handling, top-N jamo probability output.
→ [KDAA](https://github.com/aworse/KDAA) · [classism](https://github.com/aworse/classism) · [sound-autodaq](https://github.com/aworse/sound-autodaq) (automated keystroke recording)

**Von Neumann Bottleneck and Systolic Array Architecture: An Empirical Efficiency
Comparison** — Zenodo, 2026
A 2×2 systolic array built from Arduino Nano boards, comparing sequential von
Neumann execution against output-stationary and weight-stationary dataflows on
matrix multiplication. Measured cycle counts against the analytical model, with
pipelined tiling for matrices larger than the grid.
→ [10.5281/zenodo.22038219](https://doi.org/10.5281/zenodo.22038219) · [systolic-vs-von](https://github.com/regx64/systolic-vs-von)

### Projects

- **[Synapse](https://github.com/regx64/synapse)** — IDE where several AI agents work in one workspace without breaking each other's work. Code - OSS fork, a worktree per agent, edits that would collide with another agent's lines or function signatures stopped before they are made.
- **[Thrubase](https://github.com/regx64/Thrubase)** — Helps people understand codebases, including AI-written ones. Local web UI + VS Code extension, Python first.
- **[neural](https://github.com/regx64/neural)** — Neural network simulator in the browser, with shareable links. TypeScript.
- **[Cotton](https://github.com/regx64)** — A programming language and its Rust implementation. Spec v0.2, lexer working.
- **[chespedia](https://github.com/regx64/chespedia)** — Chess knowledge base. MDX content served by Next.js with a Rust backend.
- **[OpenChess](https://github.com/regx64/OpenChess)** — Find your chess opening. MDX opening guides and courses, with Stockfish.js.
- **[liner-notes](https://github.com/regx64/liner-notes)** — A community for lyric excerpts and their readings. Next.js + Supabase, full-text search over lyrics.
- **[acc](https://github.com/regx64/acc)** — Korean public online judge with BOJ-style judging and solved.ac-style levels. Rust (axum) + SvelteKit, go-judge sandbox.
- **[KSCA](https://github.com/regx64/KSCA)** — Korean Students Computer-Science Association. A national archive for student papers with persistent identifiers and versioning.
- **[math](https://github.com/regx64/math)** — My math study notes and attempts at open problems (several Erdős problems), in Markdown and LaTeX with some Lean 4 checks.
- **[paper](https://github.com/regx64/paper)** — Notes on 35 AI papers for beginners, with a reading guide and glossary.
- **Curricula** *(private)* — Interactive curriculum site for math and assembly. Fully static, with in-page grading and widgets.
- **BiCSL web** *(private)* — Website for BiCSL (Bitbang Computer Science Lab).
- **Sqimp** *(private)* — QEMU GUI wrapper. Rust + Tauri.

### Awards

- 2024 — Korea Code Fair, Hackathon Division · Finalist
- 2024 — Embedded Software Contest · President's Award, Sejong University
- 2023–2025 — Information Gifted Education Center, Busan Metropolitan Office of Education · 3-year program,
- 2023–2025 — above center, Academic Excellence Award 

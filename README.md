# Twelf Tutorial Slides

LaTeX (Beamer) source for a slide presentation by John Altidor on the [Twelf](https://twelf.org/) proof assistant. It walks through the Twelf encoding of *MiniLang*, a small language of numbers and strings, and its proofs of type safety.

**Read the PDF:** [twelf_slides.pdf](https://jgaltidor.github.io/twelf_slides/twelf_slides.pdf) (latest release; [download](https://github.com/jgaltidor/twelf_slides/releases/latest/download/twelf_slides.pdf) it instead, or find earlier versions on the [Releases](https://github.com/jgaltidor/twelf_slides/releases) page).

## The tutorial and its repositories

The tutorial is split across four repositories. The *type theory tutorial* defines MiniLang and proves its type safety on paper; the *Twelf tutorial* encodes MiniLang and those proofs in Twelf, using the source code in twelf_tutorial.

| Repository | Contents | Covers |
|---|---|---|
| [typetheory_paper](https://github.com/jgaltidor/typetheory_paper) | The paper: [PDF](https://jgaltidor.github.io/typetheory_paper/typetheory_paper.pdf) | Sections 1–6: type theory tutorial; section 7: Twelf tutorial |
| [typetheory_slides](https://github.com/jgaltidor/typetheory_slides) | Type theory slides: [PDF](https://jgaltidor.github.io/typetheory_slides/typetheory_slides.pdf) | Slides for sections 1–6 of the paper |
| [twelf_slides](https://github.com/jgaltidor/twelf_slides) (this repository) | Twelf slides: [PDF](https://jgaltidor.github.io/twelf_slides/twelf_slides.pdf) | Slides for the Twelf tutorial, in more detail than section 7 |
| [twelf_tutorial](https://github.com/jgaltidor/twelf_tutorial) | Twelf source code | The Twelf encoding of MiniLang and its machine-checked type-safety proofs; start here to run the proofs |

> [!TIP]
> **Learn the proofs with Claude.** If you use [Claude Code](https://claude.com/claude-code), the code repositories include a `/walkthrough` skill: Claude takes you through MiniLang's machine-checked type-safety proofs one step at a time, showing what the proof assistant itself reports at each step and moving your editor there. Start with [twelf_tutorial](https://github.com/jgaltidor/twelf_tutorial#walkthrough), the code that the Twelf tutorial uses. The same proofs in Rocq and Lean have it too: [minilang_rocq](https://github.com/jgaltidor/minilang_rocq#walkthrough) and [minilang_lean](https://github.com/jgaltidor/minilang_lean#walkthrough).

**Status:** these slides were written in 2013–2016 and corrected in October 2026 to match the paper and the current Twelf code; the Twelf output they quote was checked against current Twelf. Where they differ, the paper is authoritative.

## Building

You need a LaTeX distribution that provides `pdflatex` and Beamer, such as TeX Live or MacTeX.

```sh
make            # builds twelf_slides.pdf
make clean      # removes auxiliary build files
make distclean  # also removes twelf_slides.pdf
```

For a reproducible build, use the pinned toolchain in `Dockerfile` (a TeX Live 2026 snapshot, pinned by digest; the same image as typetheory_paper and the dissertation). The slides build with it with no LaTeX warnings:

```sh
docker build -t twelf-slides-tex .
docker run --rm -v "$PWD":/workdir twelf-slides-tex          # runs make
docker run --rm -v "$PWD":/workdir twelf-slides-tex make clean
```

`.devcontainer/` opens the same image in VS Code, with LaTeX Workshop set to build with `make`. It also installs Claude Code (the VS Code extension and the `claude` CLI), whose login and settings persist in a Docker volume.

Spell checking uses `cspell.json` with the project word list `project-words.txt` (names, jargon, and LaTeX identifiers); add legitimate new terms there rather than ignoring warnings. Check from the command line with `npx cspell "**/*.tex"`, or in Docker:

```sh
docker run --rm -v "$PWD":/w -w /w node:22-slim npx -y cspell@8 "**/*.tex"
```

It should report 0 issues. In the devcontainer, Code Spell Checker reports spelling and LTeX+ checks grammar; LTeX+'s own spelling rule is disabled so there is a single source of spelling warnings.

GitHub Actions (`.github/workflows/build.yml`) builds the PDF in the pinned image on every push and pull request, and fails if the build reports any LaTeX warning, an overfull or underfull box, or a spelling issue. The built PDF is attached to each run as an artifact.

## Releasing

The PDF is published as a GitHub Release asset, not committed (build outputs are gitignored). Pushing a version tag publishes it: GitHub Actions builds the tag in the pinned image, runs the same checks as every push, and creates the release with the PDF attached. It then publishes that PDF to GitHub Pages at [`https://jgaltidor.github.io/twelf_slides/twelf_slides.pdf`](https://jgaltidor.github.io/twelf_slides/twelf_slides.pdf), because GitHub serves release assets as downloads, which some browsers (such as Safari on iPhone) save without displaying; to republish it without a new release, run the workflow by hand (`gh workflow run build.yml`). The tag must be annotated; its first line becomes the release title and any further lines become the release notes:

```sh
git tag -a v1.5 -F - <<'EOF'
Twelf tutorial slides v1.5

- What changed in this release.
EOF
git push origin v1.5
```

If a check fails, no release is created. Fix the problem on `master`, then move the tag to the fixed commit and push it again (`git tag -d v1.5`, `git push origin :refs/tags/v1.5`, and tag again).

Keep the asset named `twelf_slides.pdf`: the README above, the [typetheory_paper](https://github.com/jgaltidor/typetheory_paper) and [twelf_tutorial](https://github.com/jgaltidor/twelf_tutorial) READMEs, and [jgaltidor.github.io](https://jgaltidor.github.io) link to the GitHub Pages copy, which the `pages` job downloads from `releases/latest/download/twelf_slides.pdf`; both always serve the newest release. The [typetheory_paper](https://github.com/jgaltidor/typetheory_paper) bibliography cites a specific release instead (`twelf-slides` in `refs.bib`); update it when a release is worth citing.

## License

The slides (their text and LaTeX source) are copyright John Altidor and licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0); see [`LICENSE`](LICENSE). You may share and adapt them, including commercially, as long as you give appropriate credit.

Two images are not the author's and are not covered by this license:

- `tamefj_lemma.png` is a screenshot of part of the type soundness proof of the TameFJ calculus, from the extended version of Nicholas Cameron, Sophia Drossopoulou, and Erik Ernst, "[A Model for Java with Wildcards](https://doi.org/10.1007/978-3-540-70592-5_2)" (ECOOP 2008).
- `mediumelf.png` is the Twelf logo, from the Twelf project.

# Contributing to Awesome X-Nuclei Super-Resolution

Thank you for taking the time to contribute! This repository lives and grows through community effort. Whether you are a seasoned MRI physicist or a machine learning student who just discovered X-nuclei imaging, **your contribution matters**.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
  - [Step-by-Step Workflow](#step-by-step-workflow)
- [Contribution Types](#contribution-types)
  - [Add a Paper](#-add-a-paper)
  - [Add a Dataset](#-add-a-dataset)
  - [Add a Method](#-add-a-method)
  - [Add or Update Code](#-add-or-update-code)
  - [Add a Tutorial](#-add-a-tutorial)
  - [Fix Broken Links or Typos](#-fix-broken-links-or-typos)
  - [Improve Documentation](#-improve-documentation)
- [Formatting Rules](#formatting-rules)
- [Quality Standards](#quality-standards)
- [Review Process](#review-process)
- [Good First Issues](#good-first-issues)
- [Labels](#labels)
- [Questions](#questions)

---

## Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md). We are committed to making this a welcoming space for everyone, regardless of background or experience level.

---

## How to Contribute

### Step-by-Step Workflow

```
1. Fork this repository
        │
        ▼
2. Create a descriptive branch
   git checkout -b add/paper-sodium-sr-diffusion-2024
        │
        ▼
3. Make your changes in the appropriate file
   (papers/README.md, datasets/README.md, etc.)
        │
        ▼
4. Commit with a clear message
   git commit -m "add: [1-¹³C] diffusion model SR paper (MRM 2024)"
        │
        ▼
5. Push your branch
   git push origin add/paper-sodium-sr-diffusion-2024
        │
        ▼
6. Open a Pull Request using the PR template
        │
        ▼
7. Address review feedback (if any)
        │
        ▼
8. Merged! 🎉
```

**Branch naming conventions:**

| Action | Branch name example |
|--------|-------------------|
| Adding a paper | `add/paper-[nucleus]-[method]-[year]` |
| Adding a dataset | `add/dataset-[name]` |
| Adding a code repo | `add/code-[name]` |
| Fixing a link | `fix/broken-link-[description]` |
| Improving docs | `docs/[description]` |
| Adding a tutorial | `add/tutorial-[topic]` |

---

## Contribution Types

### 📄 Add a Paper

**File to edit:** [papers/README.md](papers/README.md)

**Format:**

```markdown
- [Paper Title](https://doi.org/...) (YEAR, VENUE) — One or two sentences describing the key contribution and result. `[nucleus]` `[method-type]`
```

**Nucleus tags:** `[²³Na]` `[³¹P]` `[¹³C]` `[¹⁹F]` `[⁷Li]` `[³⁵Cl]` `[²H]` `[multi-nuclei]` `[foundations]`

**Method-type tags:** `[deep-learning]` `[CNN]` `[GAN]` `[diffusion-model]` `[transformer]` `[compressed-sensing]` `[dictionary-learning]` `[total-variation]` `[guided-SR]` `[iterative-reconstruction]` `[physics-informed]` `[algorithm-unrolling]` `[joint-reconstruction]` `[review]`

**Example:**

```markdown
- [Deep Diffusion Priors for ²³Na Brain SR](https://doi.org/10.xxxx/replace-with-real-doi) (2024, MRM) — Score-based diffusion model conditioned on ¹H T1 anatomy; achieves 6× SR with no perceptible anatomical hallucinations. `[²³Na]` `[diffusion-model]` `[guided-SR]`
```

**Rules:**
- Use the DOI link (not a preprint link) if the paper is published.
- For preprints, use arXiv or bioRxiv links and add `[preprint]` tag.
- Place the entry in the most relevant subsection.
- The description must mention the key method and/or result.
- Keep the description under two sentences.

---

### 📊 Add a Dataset

**File to edit:** [datasets/README.md](datasets/README.md)

**Format:**

```markdown
| [Dataset Name](URL) | Nucleus | Scanner (field strength) | Resolution | N (subjects) | Access | Notes |
```

**Example:**

```markdown
| [Munich ²³Na Knee](https://doi.org/10.xxxx/replace-with-real-doi) | ²³Na | 7T Siemens | 1.5mm iso | 30 | Public (request) | Paired low/high-res; T1 co-registered |
```

**Required fields:**
- Dataset name with a link to the source (paper DOI or repository)
- Nucleus type(s)
- MRI scanner manufacturer and field strength
- Native spatial resolution
- Number of subjects or samples
- Access type: `Public`, `Public (request)`, `Private`, `Simulated`
- Any notes relevant to SR use (e.g., paired data available, co-registered ¹H)

---

### 🧠 Add a Method

**File to edit:** [methods/README.md](methods/README.md)

Each method entry should include:
- **Name and category** (classical / deep learning)
- **Key idea** (1–2 sentences, beginner-friendly)
- **Pros and cons** (bullet points)
- **Reference paper** (linked)
- **Available implementation** (linked if exists)

---

### 💻 Add or Update Code

**File to edit:** [code/README.md](code/README.md)

**Format:**

```markdown
| [repo-name](https://github.com/...) | Method | Nucleus | Framework | Notes |
```

**Requirements:**
- The repository must be publicly accessible.
- Must include a README or documentation.
- Prefer PyTorch implementations; TensorFlow and JAX are also welcome.
- Add a note if the repo is a paper's official implementation.

---

### 📘 Add a Tutorial

**File to edit:** [tutorials/README.md](tutorials/README.md)

Tutorials must be:
- Self-contained (runnable from top to bottom without hidden dependencies)
- Targeted at a stated skill level: Beginner / Intermediate / Advanced
- Include expected runtime and hardware requirements

**Preferred format:** Jupyter Notebook (`.ipynb`) placed in `tutorials/`

**Alternative format:** Markdown walkthrough (`.md`) for conceptual guides

---

### 🔗 Fix Broken Links or Typos

Even small fixes are valuable. Just edit the relevant file and open a PR with the title:

```
fix: broken link to [description]
fix: typo in [section]
```

---

### 📝 Improve Documentation

Improvements to `docs/`, `README.md`, this file, or any tutorial are very welcome. If you have domain expertise and notice an inaccuracy, please fix it!

---

## Formatting Rules

| Element | Rule |
|---------|------|
| Paper titles | Title case |
| DOI links | Use `https://doi.org/...` format |
| Year | Four-digit year in parentheses: `(2024, MRM)` |
| Tags | Lowercase in backticks: `` `[²³Na]` `` |
| Tables | Align columns with spaces in source markdown |
| Notebooks | Clear all outputs before committing |
| Filenames | Lowercase, hyphen-separated: `04_unet_training.ipynb` |

---

## Quality Standards

Before submitting, verify:

- [ ] **Relevant** — Content directly relates to X-nuclei MRI super-resolution or reconstruction
- [ ] **No duplicates** — Search the file before adding; use `Ctrl+F` to check titles and DOIs
- [ ] **Accessible** — All links are working and publicly accessible
- [ ] **Described** — Every entry has a meaningful description (not just a title)
- [ ] **Formatted correctly** — Entry follows the exact format for its type
- [ ] **Nucleus tagged** — Paper and code entries have nucleus tags
- [ ] **Appropriate section** — Entry is in the most relevant subsection

---

## Review Process

All contributions are reviewed by maintainers. The typical turnaround time is **3–7 days**.

Reviewers will check:
1. Quality standards (above)
2. Formatting consistency
3. Scientific accuracy of descriptions
4. Appropriate section placement

Feedback will be given in PR comments. Please address comments and push updates to the same branch — do not close and reopen PRs.

---

## Good First Issues

If you are new to contributing to open source, start here:

| Task | Difficulty | Label |
|------|-----------|-------|
| Add a 2024 or 2025 paper to any section | Easy | `good-first-issue` |
| Fix a broken link | Easy | `good-first-issue` |
| Add a missing dataset entry | Easy | `good-first-issue` |
| Improve a description that is unclear | Easy | `good-first-issue` |
| Add a glossary term to [docs/glossary.md](docs/glossary.md) | Easy | `good-first-issue` `documentation` |
| Write a beginner tutorial notebook | Medium | `help-wanted` |
| Add a benchmark row with your own results | Medium | `help-wanted` |
| Implement and document a baseline method | Hard | `help-wanted` `enhancement` |

Browse all open issues: [Issues tab](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/issues)

---

## Labels

| Label | Meaning |
|-------|---------|
| `good-first-issue` | Easy task, ideal for first-time contributors |
| `help-wanted` | Extra attention needed, open to all |
| `documentation` | Relates to docs, tutorials, or README |
| `enhancement` | New feature or content improvement |
| `bug` | Broken link, incorrect information, formatting error |
| `paper` | Adding or updating a paper entry |
| `dataset` | Adding or updating a dataset entry |
| `code` | Adding or updating a code entry |
| `²³Na` `³¹P` `¹³C` `¹⁹F` | Nucleus-specific content |
| `in-review` | Currently being reviewed by a maintainer |

---

## Questions

- **General questions:** Open a [Discussion](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/discussions)
- **Bug reports or broken links:** Open an [Issue](https://github.com/istiyakamin/awesome-x-nuclei-super-resolution/issues/new/choose)
- **Private questions:** Email the maintainers (see README)

We look forward to your contribution! 🎉

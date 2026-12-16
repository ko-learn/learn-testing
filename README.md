# Learn Testing

An English-language website: Automated tests. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-testing/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-testing/
npm run build           # output in dist/
npm run preview
npm run lint            # checks the lessons (structure, length, register, links)
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later and Bash.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Why Write Tests, Your First Test with node:test |
| `basics/` | Assertions, Clean Test Structure, Edge Cases and Odd Input |
| `techniques/` | Test Doubles, Async Code and Time, Property-Based Testing |
| `strategy/` | The Test Pyramid, TDD and Specifications for Agents, Flaky Tests |
| `quality/` | Coverage, Misleading Tests, Testing Test Quality with Mutation |
| `automation/` | Running Tests on GitHub Actions, Reviewing Tests Written by Agents |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-testing`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-testing/`.

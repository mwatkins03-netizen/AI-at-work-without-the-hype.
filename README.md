# The Working Brief — An Interactive AI-at-Work Field Guide

A single-file, fully interactive website covering:

- **Deep dives** on ChatGPT, Claude, Gemini, Microsoft Copilot, Perplexity, and GitHub Copilot — what each is best at, where each falls short, pricing, and real use cases.
- An **"At a Glance" comparison matrix** across drafting, research, code, data, images, voice, and integration.
- A **3-question picker quiz** that recommends the right tool based on your environment, task, and privacy needs.
- A **Business Playbook** with 21 practical use cases filterable by department (Marketing, Sales, Ops, HR, Finance, Engineering, Exec).
- A **Disclosure & Attribution guide** with a live template generator — pick the context and level, copy the line.
- A **Pitfalls** section covering the six mistakes every team makes.

Everything runs client-side. No build step. No dependencies. One HTML file.

---

## Host it on GitHub Pages in 4 steps

1. **Create a new GitHub repo.** Name it whatever you like (e.g. `ai-working-brief`).
2. **Upload `index.html`** (and this README) to the root of the repo. You can drag-and-drop in the GitHub UI.
3. **Turn on Pages:** Repo → `Settings` → `Pages` → under "Build and deployment," set *Source* to **"Deploy from a branch"**, choose the `main` branch and `/ (root)` folder, and save.
4. **Wait ~30 seconds.** Your site goes live at `https://<your-username>.github.io/<your-repo>/`.

That's it. No Jekyll, no build pipeline, no Actions required.

### Optional — custom domain
Add a `CNAME` file at the repo root containing your domain (e.g. `brief.example.com`), then point a CNAME DNS record at `<your-username>.github.io`.

---

## Editing the content

Everything lives in `index.html`. The JavaScript at the bottom holds the editable data structures:

| Want to change... | Look for... |
|---|---|
| Tool cards (tagline, sweet-spot, pricing) | `<div class="tool-panel">` blocks in the HTML |
| Quiz questions, options, or results | `const questions = [...]` and `const recommendations = {...}` |
| Use cases in the Playbook | `const usecases = [...]` — add/edit objects in the array |
| Department filters | `const deptLabels = {...}` and the `#dept-filters` buttons |
| Disclosure template wording | The `generateDisclosure()` function |
| Colors, fonts, typography | CSS variables at the top of `<style>`: `--ink`, `--cream`, `--cobalt`, `--coral`, `--lime`, etc. |

### Adding a use case
Drop a new object into the `usecases` array:

```js
{
  dept: 'marketing',   // marketing | sales | ops | hr | finance | dev | exec
  title: 'Your title here',
  short: 'One-sentence description.',
  tool: 'Claude',
  how: 'Step-by-step instructions.',
  save: 'What this saves (time/money/friction).'
}
```

### Adding a tool to the Toolkit
1. Add a new `<button class="tool-tab" data-tool="yourkey">Your Tool</button>` to the `.tool-tabs` element.
2. Copy an existing `<div class="tool-panel">` block, change `data-panel="yourkey"` and `data-tool="yourkey"`, and fill in the content.
3. Optionally add a unique color swatch at the bottom of the CSS (search for `tool-card-main[data-tool=`).

---

## Design notes

- **Fonts:** [Fraunces](https://fonts.google.com/specimen/Fraunces) (display) + [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (body) + JetBrains Mono (accents). Loaded from Google Fonts.
- **Aesthetic:** Editorial / zine. Warm cream paper, bold display serif, confident color blocking (cobalt, coral, lime), subtle paper-grain texture.
- **Responsive:** Works from ~360px up. Grid collapses gracefully on mobile.
- **Accessibility:** Semantic HTML, focusable controls, visible focus states, aria-hidden on decorative shapes. Consider running axe-core if you extend it.

---

## License

MIT — use it, fork it, edit it, make it your own.

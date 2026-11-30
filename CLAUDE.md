# mcfallprod_website

Marketing website for McFall Productions.

## Stack

- **Vite + React 18 + TypeScript**, styled with **Tailwind CSS**.
- Icons via `lucide-react`. ESLint configured (`eslint.config.js`).
- Entry `index.html` → `src/main.tsx` → `src/App.tsx`; UI in `src/components/`,
  helpers in `src/utils/`, global styles in `src/index.css`.

## Commands

```bash
npm install
npm run dev         # local dev server
npm run build       # production build -> dist/
npm run preview     # preview the build
npm run lint        # eslint .
npm run typecheck   # tsc --noEmit -p tsconfig.app.json
```

Run `npm run typecheck` and `npm run lint` before considering a change done.

## Notes

- Tailwind config in `tailwind.config.js`; PostCSS in `postcss.config.js`.
- TS is split across `tsconfig.app.json` (app) and `tsconfig.node.json` (tooling).

## Reviewing changes (pull requests and previews)

- Site changes go on a branch with a pull request into `main`. Pushing to `main` deploys the live site.
- Each PR gets a preview at `https://mcfallprod.com/pr-preview/pr-<number>/`; the link is posted on the PR about 2 minutes after each push.
- **While Scott or Lauren is reviewing a PR preview, their feedback is a PR comment, not an edit.** Post it with `gh pr comment <number>` in plain words, naming the element (for a selected element or a drawing, describe what it points at). Do not change files.
- Edit only when told to act ("fix it", "fix the PR comments on #N"). Then read all PR comments, make the changes on that PR's branch, push, and reply on the PR with what changed.

## Live homepage (minimal design)

- **As of 2026-10-22 the new website is live and final** on mcfallprod.com: the minimal design in `mcfall-website/minimal/` with the discovery copy (hero "We make every **podcast episode** findable.", "podcast episode" in gold #b8892a; the "One episode. One strong title. Everywhere." section), the gold pickaxe favicon, and the free audit popup. This is the version Scott and Lauren chose (PR #21, restored in PR #27). Treat it as the baseline; change it only through a reviewed PR.
- How it's built: `deploy.yml` runs `npm run build` (for CNAME, favicon, og.png, `/referral/`), copies the draft's images and `scrollcraft.js` into `dist/`, and runs `node mcfall-website/minimal/live.mjs dist/index.html`, which wraps the built page in the real head (title "McFall Productions | Podcast discovery and production", share tags, Google Analytics). GitHub Pages serves the `gh-pages` branch ("Deploy from a branch"); keep it that way or PR previews break.
- To change the homepage: edit `mcfall-website/minimal/src/page.html`, run `node build.mjs` in that folder (needs the `nateherk-design` plugin, or `SCROLLCRAFT_CSS`), commit the rebuilt `index.html`, and open a PR into `main`. **Merging into `main` puts it live within ~2 minutes, so never merge without Scott's explicit OK.** Before merging, bring the branch up to date with `main` and check the result: two PRs merged on top of each other duplicated and broke sections on 2026-10-22.
- Free audit popup: posts to Web3Forms (`api.web3forms.com/submit`, emails team@mcfallprod.com; FormSubmit was dropped 2026-11-04 after a Cloudflare 522 outage). It never opens the visitor's mail app; the thank-you shows only when Web3Forms confirms; a failure or a 12-second timeout shows a note with team@mcfallprod.com.
- Newsletter consent in that popup: US browser time zones get a required audit + newsletter box; all others, including unknown, get an optional unticked box (GDPR, CASL). Add someone to the newsletter only if their `newsletter_consent` starts with YES. Ticked boxes also post to MailerLite (account 2835689, form "Website audit popup - Newsletter", group "Newsletter"; reCAPTCHA and double opt-in are off on that form, or the background post fails). Every newsletter needs the mailing address (69 Grandview Rd, Asheville, NC 28806) and an unsubscribe link. That address goes in emails only: keep it off the website (Lauren, 30 Nov 2026). Google Analytics loads only for those same US time zones (`live.mjs` reads the page's `US_ZONES` list), so non-US traffic doesn't appear in reports. Keep `/privacy/` (`public/privacy/index.html`) accurate when adding trackers, forms or vendors.
- `src/App.tsx` (the old React homepage) is no longer what visitors see. On 2026-11-12 the `GH` branch was renamed to `main` (now the default and only live branch); the old React `main` is kept only as the tag `archive/old-react-main`. Never restore it or deploy from it. `mcfall-website/` (scroll version) is a draft only.
- Every PR preview carries the homepage at `https://mcfallprod.com/pr-preview/pr-<number>/drafts/minimal/`; the preview is removed when the PR closes or merges. Feedback there is a PR comment (rules above). The claude.ai review link (https://claude.ai/artifact/54grxFFPugQwNP1QGanWd3) is only updated from Scott's account.

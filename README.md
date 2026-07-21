# Privacy / support site — publish to GitHub Pages

These files are a small Jekyll site for the app's **Privacy Policy** and
**Support** pages (App Store Connect requires a public URL for each). GitHub Pages
is free for public repos, HTTPS included.

## Files

| File | Becomes |
|---|---|
| `index.md` | the landing page `/` |
| `privacy-policy.md` | `/privacy-policy` |
| `support.md` | `/support` |
| `_layouts/default.html` | the shared look (dark/light aware) — no stock theme |
| `_config.yml` | site title/description |

## Publish (once)

1. Create a **new public repo** on GitHub under **GBT3101**, e.g.
   `rock-paper-scissors-app`.
2. Copy the **contents of this `site/` folder** into the repo root (so
   `privacy-policy.md` sits at the repo root, not under `site/`).
3. Push to `main`.
4. Repo **Settings → Pages → Source: `main` / root** → Save.
5. After ~1 minute the URLs are live:
   - `https://GBT3101.github.io/<repo>/privacy-policy`
   - `https://GBT3101.github.io/<repo>/support`
6. Open both in a browser to confirm, then paste them into App Store Connect
   (Privacy Policy URL under **App Information**; Support URL under the version).

## After submitting

Apple re-checks these URLs during review and on later updates. **Do not rename,
delete, or make the repo private after you submit.** To edit the text, change the
markdown and push — Pages rebuilds automatically.

> Whichever repo name you choose, update the two URLs in `../release.md` §4 to
> match.

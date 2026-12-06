# Quinn Studios — Privacy Policy site

Static site hosting the privacy policies for ClipStudy and FocusBlock
(Chrome extensions). Plain HTML + one CSS file, no build step, $0.

## Live URLs
- Index: https://srgtrambo.github.io/quinn-studios-privacy/
- ClipStudy: https://srgtrambo.github.io/quinn-studios-privacy/clipstudy.html
- FocusBlock: https://srgtrambo.github.io/quinn-studios-privacy/focusblock.html

## Hosting
- **Live now: GitHub Pages**, repo `SrgtRambo/quinn-studios-privacy`, branch `main`, path `/`. Verified 5 Dec 2026: all pages return 200 with the full policy text from `../clipstudy/PRIVACY.md` and `../focusblock/PRIVACY.md`.
- **Vercel: NOT deployed.** The Vercel connector in this environment is not connected (`vercel status` → `connection_required: true`), and the task forbids browser sign-in work. If Jones connects Vercel later, `vercel.json` (cleanUrls) is already here and the site deploys as a static site with Framework Preset "Other" — then update the two STORE-LISTING.md files with the Vercel URLs.
- If a policy changes, edit the `.html` here AND the matching `PRIVACY.md` in the extension folder, then push — Pages rebuilds automatically.

## Still needs a tap (not this site's job)
- Chrome Web Store developer account: $5 one-time, parent pays + owns the account. Do not submit anything to the store until then.
- Pro checkout (licence endpoint + Stripe webhook): outline only in `../pro-landing-outline.md` — do not build a live checkout until approved.

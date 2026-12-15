---
name: new-business-dash
description: The owner's code word for the NEW towel brand dash (The Rough Towel Company) (a separate business from Routerbits). Use whenever the owner says "new business dash", "new bus dash", "newbus", "newbus dash", "the towel brand", "the rough towel company", or asks about the towel brand, its sourcing or the public dash at newbus.morganadams.workers.dev.morganadams.workers.dev.
---

# New Business Dash (The Rough Towel Company)

1. **Send the link first:** https://newbus.morganadams.workers.dev/ (public, Cloudflare Workers).
2. Use the repo `routerbitsMORGAN/NEWBUS` (attach with `add_repo`, owner `routerbitsMORGAN`, repo `NEWBUS`, access push, and clone it if it is not in the session). Read `CLAUDE.md` in the repo root: it is the source of truth for the brand, the hero avatar (Jennifer, the Woman Coming Into Her Own, American women 40 to 60), the voice, what is still open, and how deployment works. Answer from it and never ask the owner to re-explain what is written there.
3. This is a **separate business from Routerbits.** Never use Routerbits data, CNC personas or the `ad-command-centre` repo.
4. To change the page: edit `public/index.html`, commit and push to `main`. Cloudflare deploys in about a minute. Tell the owner to check in an Incognito window.
5. Keep the build command empty, keep it a static site, and never connect the Cloudflare project to `ad-command-centre`.
6. Ask for the open items (supplier, price, market (UK or US), founder-led or faceless) rather than guessing.

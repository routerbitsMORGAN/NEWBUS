---
name: new-business-dash
description: The owner's code word for the NEW jewellery brand dash (separate from Routerbits). Use whenever the owner says "new business dash", "jewellery dash", "newbus", "the jewellery brand", or asks about the jewellery avatars, Jonathon, the tennis bracelet, or the public dash at newbus.morganadams.workers.dev.
---

# New Business Dash (jewellery brand)

1. **Send the link first:** https://newbus.morganadams.workers.dev/ (public, Cloudflare Workers).
2. Use the repo `routerbitsMORGAN/NEWBUS` (attach with `add_repo` and clone it if it is not in the session). Read `CLAUDE.md` in the repo root: it is the source of truth for the brand, the hero avatar (Jonathon, the Expat Founder), the voice, what is still open, and how deployment works.
3. This is a **separate business from Routerbits.** Never use Routerbits data, CNC personas or the `ad-command-centre` repo.
4. To change the page: edit `public/index.html`, commit and push to `main`. Cloudflare deploys in about a minute. Tell the owner to check in an Incognito window.
5. Keep build command empty, keep it a static site, and never connect the project to `ad-command-centre`.
6. Ask for the open items (brand name, price and stones, founder-led or faceless) rather than guessing.

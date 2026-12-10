# Notes for Claude

## Code word: "new business dash"

When the owner says **"new business dash"**, **"jewellery dash"**, **"newbus"** or **"the jewellery brand"** (any case), they mean this repo (`routerbitsMORGAN/NEWBUS`), the public dash for their NEW jewellery brand. It is **a separate business from Routerbits**. Never mix the two, and never use Routerbits data, CNC avatars or the `ad-command-centre` repo here. Do this straight away, without asking what it is:

1. Send the live link first: https://newbus.morganadams.workers.dev/
2. Use this repo (clone it if it is not in the session; `add_repo` owner `routerbitsMORGAN`, repo `NEWBUS`). Treat this file as the source of truth.
3. Answer from this file first. Do not ask the owner to re-explain anything written here.

## The business

- **Product (first piece):** silver square-cut tennis bracelet with a hidden box clasp. Price and stones (moissanite, lab diamond, cubic zirconia, real diamond) are **still to confirm**: ask before claiming either.
- **Who it's for:** **men only**. Young entrepreneurs with a *London personality*: sharp, ambitious, understated, quietly confident. Digital nomads who like living a bit flash but **don't have loads of cash yet**. Mostly British expats abroad, but London-minded entrepreneurs anywhere count.
- **Price angle:** value. "Looks premium, priced fair". Never say "cheap".
- **Positioning:** British heritage, craftsmanship and class. Flash with taste, never tacky.
- **Hero avatar:** **Jonathon, the Expat Founder** (21 to 27). One hero ICP first. Further avatars and subsets (Milestone Buyer, Image Builder, Creator, the Gifter) come later, one at a time.

## Brand voice (draft, confirm with owner)

British, dry, confident and straight about price. Understated: never shout "luxury". Plain-spoken, short sentences, no hype words ("iconic", "elevated"). A light wink, never at the customer's expense. Sounds like a sharp mate from London who's good with money.
Sample lines: "Looks like a grand. Doesn't cost one." / "London taste. Nomad budget." / "Dress for where you're going." / "Flash with taste."

## Still open (ask the owner)

Brand name; price and stones; founder-led (owner on camera) or faceless; brand face and look; whether more avatars/subsets are wanted.

## How the site works

- Static site: `public/index.html` holds the whole page (data inline). `wrangler.jsonc` points Cloudflare at `./public`. There is **no build step**.
- Hosted on Cloudflare Workers, project **`newbus`**, connected to this repo, production branch **`main`**. **Build command must stay empty**; deploy command is `npx wrangler deploy`.
- **Pushing to `main` deploys automatically in about a minute.** To change the site: edit `public/index.html`, push to `main`, then check in an Incognito window (browsers cache).
- The site is **public** (no login). Do not put private numbers, supplier costs or secrets in it. Offer Cloudflare Access if the content gets sensitive.
- Never connect the `newbus` project to `ad-command-centre`; that would publish the private Routerbits Dash.
- Cloudflare's GitHub app has access to all repositories; the Claude GitHub app is installed so Claude can push here.
- Profiles are judgement calls built from conversation, not measured data. Label them as drafts.

## Owner preferences

Plain, short steps; the owner is not technical, so give exact click paths. Keep one thing at a time.

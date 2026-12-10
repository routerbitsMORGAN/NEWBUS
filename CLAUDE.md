# Notes for Claude

## Code word: "new business dash"

When the owner says **"new business dash"**, **"jewellery dash"**, **"newbus"** or **"the jewellery brand"** (any case), they mean this repo (`routerbitsMORGAN/NEWBUS`), the public dash for their NEW jewellery brand. It is **a separate business from Routerbits**. Never mix the two, and never use Routerbits data, CNC avatars or the `ad-command-centre` repo here. Do this straight away, without asking what it is:

1. Send the live link first: https://newbus.morganadams.workers.dev/
2. Use this repo (clone it if it is not in the session; `add_repo` owner `routerbitsMORGAN`, repo `NEWBUS`). Treat this file as the source of truth.
3. Answer from this file first. Do not ask the owner to re-explain anything written here.

## The business

**Direction changed on 10 Dec 2026.** The hero market is now **women aged 42 to 55**, not young men.

- **Hero avatar:** **Claire, the Woman Coming Into Her Own** (42 to 55, centred on her late 40s). Her full profile is the first tab on the dash.
- **Product:** a jewellery range. Everyday never-take-off pieces (hoops, chains, pendants, stacking rings) plus one investment sparkle piece, the slim silver square-cut tennis bracelet with a box clasp. The owner can get a custom version for about 7 USD (almost certainly plated with cubic zirconia); a 925 silver with moissanite version is being considered. Materials, price and supplier are **still to confirm**: ask before claiming any.
- **Positioning:** made for women her age and shown on women her age; built for real life (waterproof, tarnish-proof, a clasp that holds); honest pricing, no fake RRP or fake discounts.
- **Second audience:** men buying it for her as a gift.
- **Parked:** Jonathon (removed from the dash on 10 Dec 2026; men 21 to 27, low order value, crowded), the Tradesman Done Good (men 35 to 55, hard to sell with paid ads), the Woman Who's Earned It (50 to 65, may come back).
- **After first sales:** call customers (with recording consent) and have Claude read the transcripts to sharpen the avatar and ads.

## Brand voice (draft, confirm with owner)

Draft written for the old men's market; needs rewriting for Claire. Was: British, dry, confident and straight about price. Understated: never shout "luxury". Plain-spoken, short sentences, no hype words ("iconic", "elevated"). A light wink, never at the customer's expense. Sounds like a sharp mate from London who's good with money.
Sample lines: "Looks like a grand. Doesn't cost one." / "London taste. Nomad budget." / "Dress for where you're going." / "Flash with taste."

## Still open (ask the owner)

Brand name; materials, price and supplier; founder-led (owner on camera) or faceless; brand face and look; whether more avatars/subsets are wanted.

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

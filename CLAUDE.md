# Notes for Claude

## Code word: "new business dash"

When the owner says **"new business dash"**, **"jewellery dash"**, **"newbus"** or **"the jewellery brand"** (any case), they mean this repo (`routerbitsMORGAN/NEWBUS`), the public dash for their NEW jewellery brand. It is **a separate business from Routerbits**. Never mix the two, and never use Routerbits data, CNC avatars or the `ad-command-centre` repo here. Do this straight away, without asking what it is:

1. Send the live link first: https://newbus.morganadams.workers.dev/
2. Use this repo (clone it if it is not in the session; `add_repo` owner `routerbitsMORGAN`, repo `NEWBUS`). Treat this file as the source of truth.
3. Answer from this file first. Do not ask the owner to re-explain anything written here.

## The business

**Niche decided 11 Dec 2026: plus-size jewelry** (rings and bracelets in extended sizes that flatter real hands) for American women 40 to 60. Keep the dash focused on this; remove anything not relevant.

**Direction changed again on 10 Dec 2026.** The hero market is now **American women aged 40 to 60**. One hero avatar, plus four sub-avatars (Michelle, Lisa, Debbie, Megan), all under a possible 'love your hands' brand.

- **Hero avatar:** **Jennifer, the Woman Coming Into Her Own** (40 to 60, centred on 45 to 55, US suburbs). Her full profile is the first tab on the dash. Write customer-facing copy in US English.
- **Product:** a jewelry range. Everyday never-take-off pieces (huggie hoops, chains, pendants, stacking rings) plus one investment sparkle piece, the slim silver square-cut tennis bracelet with a box clasp. The owner can get a custom version for about 7 USD (almost certainly plated with cubic zirconia); a 925 silver with moissanite version is being considered. Materials, price and supplier are **still to confirm**: ask before claiming any.
- **Positioning:** made for women her age and shown on women her age; built for real life (waterproof, tarnish-proof, a clasp that holds); honest pricing; fast US shipping with duties included.
- **Shipping: China to the US, never via the UK** (decided 11 Dec 2026). The US ended duty-free entry for small parcels (China May 2025, all countries 29 Aug 2025); duty on China jewelry is roughly 30 to 40% and changing. Still to choose: supplier ships direct (duties paid) or bulk to a US 3PL. Country of origin 'Made in China'.
- **Sub-avatar (added 10 Dec 2026, owner's request):** **Michelle, rings for fuller fingers**, part of Jennifer's market. Potential product line: wider bands and bold-stone rings (ovals, three-stones, eternity bands) in 925 silver with moissanite, shown on fuller hands with ring size labelled. Never say chubby or fat in ads. Evidence is on the Research tab.
- **Sub-avatar 2 (added 10 Dec 2026):** **Lisa, jewelry for hands she's self-conscious about (veins)**. Hero product: the slim tennis bracelet (sparkle at the wrist draws the eye from the back of the hand), plus a statement ring. Never say veiny or old in ads.
- **Sub-avatar 3 (added 10 Dec 2026):** **Debbie, rings that fit over the knuckle** (knuckle bigger than finger base, rings spin). Product idea: 'knuckle fit' rings with sizing beads built in, two-size guide.
- **Sub-avatar 4 (added 11 Dec 2026):** **Megan, rings for bigger hands** (tall, athletic, practical; dainty rings make her hands look bigger; wants nothing that sticks out). Design idea: wider flat bands, low flush-set stones, signets.
- **Hero photos** in `public/img/` are reference images the owner supplied; do not use them in ads (not owned).
- **Parked ideas, not on the dash:** Claire (UK women 42 to 55), men buying for her as a gift, the Tradesman Done Good, the Woman Who's Earned It.
- **After first sales:** call customers (with recording consent, following US state laws) and have Claude read the transcripts to sharpen the avatar and ads.

## Towel pivot (15 Dec 2026)

The owner said he is **changing products to a towel brand: "Scratchy towels that actually dry you"** (crisp, firm, fast-drying towels). A **Brand** tab (first tab, `brandPage()` in `public/index.html`) holds the headline and the social proof: soft proof of concept and proof there is demand. The proof there is category and competitor evidence (Onsen, Wirecutter and others), not our own; keep "not proven yet" notes until we have samples and ad tests. Target buyer, product spec, supplier and price are **not decided** (women 40 to 60 was floated, with a softness conflict). The jewelry tabs are left in place until the owner says to remove them. Ask before treating towels as the only business.

## Daily to-do

The owner works on this business daily. Each evening, add a new section to the **To-do** tab (object `key: "todo"`, sections with `todo: true`) for the next day, newest at the top, short and in priority order. Carry over anything unfinished.

## Brand voice

Not written yet. Build it from studying US plus-size brands (mostly clothing, lingerie, swimwear, shoes: how they speak to her, words used and avoided) plus real customer comments. Write it with the owner; do not reuse the old men's-market voice.

## Still open (ask the owner)

Brand name; materials, price and supplier; founder-led (owner on camera) or faceless; brand face and look; whether to add more avatars later (sticking with these four sub-avatars for now).

## How the site works

- Static site: `public/index.html` holds the whole page (data inline in `const A=[...]`). Layout (11 Dec 2026): one **Avatars** tab showing every avatar as a card (photo, 5 bullets from the `who1`, `worry`, `want`, `sell`, `hook` fields, and a Read more that opens the full profile in place), plus Market, Research and Setup checklist tabs (objects with a `tab` field). Page sections are collapsible. `wrangler.jsonc` points Cloudflare at `./public`. There is **no build step**.
- Hosted on Cloudflare Workers, project **`newbus`**, connected to this repo, production branch **`main`**. **Build command must stay empty**; deploy command is `npx wrangler deploy`.
- **Pushing to `main` deploys automatically in about a minute.** To change the site: edit `public/index.html`, push to `main`, then check in an Incognito window (browsers cache).
- The site is **public** (no login). Do not put private numbers, supplier costs or secrets in it. Offer Cloudflare Access if the content gets sensitive.
- Never connect the `newbus` project to `ad-command-centre`; that would publish the private Routerbits Dash.
- Cloudflare's GitHub app has access to all repositories; the Claude GitHub app is installed so Claude can push here.
- Profiles are judgement calls built from conversation, not measured data. Label them as drafts.

## Owner preferences

Plain, short steps; the owner is not technical, so give exact click paths. Keep one thing at a time.

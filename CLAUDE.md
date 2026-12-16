# Notes for Claude

## Code word: "new business dash"

When the owner says **"new business dash"**, **"newbus"**, **"the towel brand"** or **"the rough towel company"** (any case), they mean this repo (`routerbitsMORGAN/NEWBUS`), the public dash for their NEW brand, **The Rough Towel Company**. It is **a separate business from Routerbits**. Never mix the two, and never use Routerbits data, CNC avatars or the `ad-command-centre` repo here.

1. Send the live link first: https://newbus.morganadams.workers.dev/
2. Use this repo (clone it if it is not in the session; `add_repo` owner `routerbitsMORGAN`, repo `NEWBUS`). Treat this file as the source of truth.
3. Answer from this file first. Do not ask the owner to re-explain anything written here.

## The business (decided 14 to 15 Dec 2026)

**The jewelry / ring business was dropped on 15 Dec 2026 and removed from the dash.** Only The Rough Towel Company belongs here. Remove anything that is not about it.

- **Name:** The Rough Towel Company. **Slogan:** "Soft moves, rough removes." Descriptor: "Scratchy towels that actually dry you." Wordmark colours: light blue `#4FA8E8` and blue `#0057B8`. The logo is a text placeholder.
- **Domain:** `theroughtowelcompany.com` (Namecheap, bought around 15 Dec 2026). Handles and UK trademark not yet checked.
- **Market:** UK first (US second). Not confirmed.
- **Product idea:** a firm, textured, thin-to-light 100% cotton bath towel with no softener, silicone or coating. Working pick: small-square waffle at about 280 to 340 GSM, with a short-loop terry and a heavier uncoated towel as controls. Must dry you in one pass, leave no fluff, stay crisp after washing. Second product idea: a soft robe ("Towels rough, robes soft").
- **Avatars:** five on the **All avatars** tab (one row each): The Properly-Dry Showerer (blue box; merged with Scratchy-towel fans, no exfoliation wording), Skin-first scrubbers (the TARGET, dark blue box), Sweat-acne gym-goers (draft: young men who go to the gym, no proof yet), Lint-haters, Musty-towel haters (blue box). The three boxed ones have deep-dive cards and a social proof section below the table. Owner adds avatars in five lines: main desire (with a verbatim quote), buying motivator, biggest frustration, trigger moment, must believe.
- **Sourcing:** the owner is searching 1688 and Alibaba. Links go on the **Product links** tab (`PL` array in `public/index.html`, objects with `name`, `url`, `site`, `price`, `moq`, `gsm`, `notes`). Add links the owner sends.
- **Claims:** everything on the Brand tab is category and competitor evidence plus self-selected Reddit posts, not our own data. Drying speed, thinness and "stays rough after 10 washes" are unproven until sample tests.

## The tabs (15 Dec 2026)

Brand (hero, UP, pains, product development, social proof, notes), All avatars, Buying motivator (draft map), Market sophistication, Product links, Tools to use, Expenses, Notes (empty on purpose), Market (empty on purpose), Setup checklist, To-do, Ad swipe (empty).

## Daily to-do

Each evening, add a new section to the **To-do** tab (object `key: "todo"`, sections with `todo: true`) for the next day, newest at the top, short and in priority order. Carry over anything unfinished.

## How the site works

- Static site: `public/index.html` holds the whole page (data inline in `const A=[...]`, Brand tab in `brandPage()`). Screenshots are in `public/img/proof/`.
- Hosted on Cloudflare Workers, project **`newbus`**, connected to this repo, production branch **`main`**. **Build command must stay empty**; deploy command is `npx wrangler deploy`.
- **Pushing to `main` deploys automatically in about a minute.** New images can return 404 for up to a minute after the push. Check in an Incognito window (browsers cache).
- The site is **public** (no login). Do not put private numbers, supplier costs or secrets in it. Offer Cloudflare Access if the content gets sensitive.
- Never connect the `newbus` project to `ad-command-centre`; that would publish the private Routerbits Dash.
- Reddit usernames are left out of text quotes. Some screenshots show them.

## Owner preferences

Plain, short steps; the owner is not technical, so give exact click paths. Keep one thing at a time. Keep replies concise.

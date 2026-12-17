# Notes for Claude

## Code word: "new business dash"

When the owner says **"new business dash"**, **"newbus"**, **"the towel brand"** or **"the dry towel company"** (any case), they mean this repo (`routerbitsMORGAN/NEWBUS`), the public dash for their NEW brand, **The Dry Towel Company**. It is **a separate business from Routerbits**. Never mix the two, and never use Routerbits data, CNC avatars or the `ad-command-centre` repo here.

1. Send the live link first: https://newbus.morganadams.workers.dev/
2. Use this repo (clone it if it is not in the session; `add_repo` owner `routerbitsMORGAN`, repo `NEWBUS`). Treat this file as the source of truth.
3. Answer from this file first. Do not ask the owner to re-explain anything written here.

## The business (decided 14 to 15 Dec 2026)

**The jewelry / ring business was dropped on 15 Dec 2026 and removed from the dash.** Only The Dry Towel Company belongs here. Remove anything that is not about it.

- **Name:** The Dry Towel Company. **Slogan:** "Soft moves, ours removes." Descriptor: "Towels that actually dry you, and dry 2.3x quicker than a fluffy towel." (changed by the owner 17 Dec 2026; the 2.3x is from our own timed test against a fluffy towel, so keep the comparison as "a fluffy towel", not "standard towels") Wordmark colours: light blue `#4FA8E8` and blue `#0057B8`. Logo is variant 03 (white on navy `#10254F`, `img/logo-full.jpg`); header bar is navy `#10254F`. Brand colours (Brand tab and Blue-Print): Deep navy `#10254F`, Soft white `#FAF8F4`, Sand `#D8C9AE` (added by the owner 17 Dec 2026). Decided brand colours: deep navy `#10254F` and soft white `#FAF8F4` (Brand colours card on the Brand tab). Brand font: Tenor Sans (file in `public/fonts/`, card on the Brand tab). More still being decided.
- **Domain:** `theroughtowelcompany.com` (Namecheap, bought around 15 Dec 2026). Handles and UK trademark not yet checked.
- **Market:** UK first (US second). Not confirmed.
- **Product idea:** a firm, textured, thin-to-light 100% cotton bath towel with no softener, silicone or coating. Working pick: small-square waffle at about 280 to 340 GSM, with a short-loop terry and a heavier uncoated towel as controls. Must dry you in one pass, leave no fluff, stay crisp after washing. Second product idea: a soft robe ("Towels rough, robes soft").
- **Avatars:** five on the **All avatars** tab (one row each): The Properly-Dry Showerer (blue box; merged with Scratchy-towel fans, no exfoliation wording), Skin-first scrubbers (the TARGET, dark blue box), Sweat-acne gym-goers (draft: young men who go to the gym, no proof yet), Lint-haters, Musty-towel haters (blue box). The three boxed ones have deep-dive cards and a social proof section below the table. Owner adds avatars in five lines: main desire (with a verbatim quote), buying motivator, biggest frustration, trigger moment, must believe.
- **Claims:** everything on the Brand tab is category and competitor evidence plus self-selected Reddit posts, not our own data. Drying speed, thinness and "stays rough after 10 washes" are unproven until sample tests.

## The tabs (15 Dec 2026)

Brand (hero, UP, pains, product development, social proof, notes), All avatars, Buying motivator (draft map), Market sophistication, Blue-Print (17 Dec 2026; owner: Onsen is the blueprint for our brand. Table with Onsen on the left and The Dry Towel Company on the right (blue), rows in `BLUEPRINT` in `public/index.html`: brand name, logo, slogans (ours: "Soft moves, ours removes." and "Towels that actually dry you, and dry 2.3x quicker than a fluffy towel."; Onsen has no official slogan, so its homepage headline and live-ad headline are shown), guarantee, towel material (both 100% cotton), cotton origin (Onsen: grown in the U.S.; ours: Peru, hand-harvested Tangüis cotton, and Turkey, "naturally crisp", owner confirmed 17 Dec 2026), designed in (Onsen: New York, US per its FAQ, which also says made in Vietnam and China; ours: London, UK) and bath towel size (Onsen 31 x 57 in / 79 x 145 cm; ours 70 x 140 cm from the My product tab), weight (Onsen 16.5 oz / 470 g from its product page; ours 270 g from the My product tab) and GSM (calculated as weight divided by area: Onsen about 410, ours about 276; Onsen states no GSM), care (the same four care lines for both: wash before first use; wash every 3-4 days in cold water, gentle cycle; tumble dry low with wool dryer balls; no fabric softeners or conditioners; Onsen's wording is from its bath towel page, ours is the owner's) and brand colours (Onsen blue #0F4C81, steel blue #466993, light blue #CEE5FA, white; ours deep navy #10254F, soft white #FAF8F4 and sand #D8C9AE) so far (Onsen: 60-day full refund, customer pays return postage; ours: 90-day money-back guarantee, "Use them, wash them, and live with them for 90 days.", refund, own small print (90-day returns even if used, customer pays return shipping, used towels carry a 25% fee because we cannot resell them and it goes towards recycling, unused towels have no fee and can be exchanged, original shipping not refunded, no returns on Final Sale, faulty or wrong item fully covered) (owner's wording, 17 Dec 2026; no comparison lines to Onsen in our cell, the owner does not want them; more USP-based ways of restating the offer to come)), owner sends the rest; Onsen logo saved as `img/onsen-logo.png` from its website), Competition research (17 Dec 2026; two sub-tabs, "Served / saturated avatars" and "Underserved avatars", hashes `cp-served` and `cp-under`; data in `COMPAV` in `public/index.html`). **Avatar format for competitor avatars (owner, 17 Dec 2026):** Who (role and situation in one line), Pain (the problem, in their words), Driver (the emotion behind it), Objection (what they believe or have tried), Trigger + proof (what makes them buy and what convinces them). **Onsen ad count on the dash (owner's instruction, 17 Dec 2026): the Onsen brand card, the competitor table and the "Waffle towel ads live" row all say "655 ads live total".** Brandsearch disagrees: 655 is every Onsen ad it has ever recorded (ended ones included), 38 are flagged active but 22 of those were last seen on 7 Sept, and only 5 were seen running between 10 and 14 Dec (checked 17 Dec 2026; Meta's Ad Library is blocked from the cloud session). The owner chose 655. Do not change it back without asking, but mention the Brandsearch figures if the count comes up. Served tab has one avatar so far, Onsen's "The Fresh-Towel Upgrader", read from the Ad swipe ads; Underserved is empty), Tools to use, Expenses, Notes (empty on purpose), Market (empty on purpose), To do list, Ad swipe (empty).

## Daily to-do

Each evening, add a new section to the **To do list** tab (object `key: "todo"`, sections with `todo: true`) for the next day, newest at the top, short and in priority order. Carry over anything unfinished.

## How the site works

- Static site: `public/index.html` holds the whole page (data inline in `const A=[...]`, Brand tab in `brandPage()`). Screenshots are in `public/img/proof/`.
- Hosted on Cloudflare Workers, project **`newbus`**, connected to this repo, production branch **`main`**. **Build command must stay empty**; deploy command is `npx wrangler deploy`.
- **Pushing to `main` deploys automatically in about a minute.** New images can return 404 for up to a minute after the push. Check in an Incognito window (browsers cache).
- The site is **public** (no login). Do not put private numbers, supplier costs or secrets in it. Offer Cloudflare Access if the content gets sensitive.
- Never connect the `newbus` project to `ad-command-centre`; that would publish the private Routerbits Dash.
- Reddit usernames are left out of text quotes. Some screenshots show them.

## Owner preferences

Plain, short steps; the owner is not technical, so give exact click paths. Keep one thing at a time. Keep replies concise.

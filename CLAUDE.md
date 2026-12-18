# Samt Cases — project notes for Claude

Samt Cases (brand: **Samt**) sells aluminum iPhone covers that customers personalize with five metal stickers. Market: Kuwait. Live at **https://samtcases.com** since 18 December 2026.

Business plan (to-do list, open decisions): https://claude.ai/artifact/KTAxVC3duQwKMfpYWZvV2x

## How the pieces fit

| Piece | Where | Notes |
|---|---|---|
| Website | `index.html` in this repo | The whole store in one file: builder, cart, WhatsApp checkout, admin, photo studio. English + Arabic (RTL). |
| Store settings | `catalog.json` | Written by the admin's **Publish** button. Holds `config` (prices, colors, models, banner), `cats` and `stickers` overrides. Empty file = built-in defaults. |
| Photos | `media/*.png` | Uploaded by the admin's photo studio (background removed, cropped). |
| Hosting | Netlify project **samt-cases** | Deploys `main` automatically (`netlify.toml` publishes `.`). Free plan: 300 credits/month, 15 per deploy. |
| Domain | samtcases.com (Namecheap) | ALIAS `@` → apex-loadbalancer.netlify.com, CNAME `www` → samt-cases.netlify.app. HTTPS by Netlify. |
| Admin | https://samtcases.com/#admin | Unlocked with the owner's GitHub fine-grained key (Contents read/write on `samt` only), kept in their browser. Edits collect as a draft; one **Publish** = one commit = one deploy. |
| Orders | WhatsApp +965 9805 8096 | Checkout opens WhatsApp with name, phone, area, address, payment choice, every sticker + metal, and a design code (`SC1-…`, base64 JSON of the design). |

## Product decisions (keep unless the owner changes them)

- Cover colors: **Silver, Black, Rose gold**. Sticker metals: Gold, Silver, Rose gold, Gunmetal.
- **5 fixed sticker spots, scatter layout** (no layout picker). **All 5 stickers are free**; price depends only on cover color and iPhone model.
- Price = cost × markup (2.6), rounded up to 0.250 KWD; Pro Max adds 0.400 KWD cost. Costs are still samples.
- Currency **KWD**, 3 decimals (`13.750 KWD`, Arabic `د.ك`).
- Five collections: Sports & games, Adventure, Letters & icons (Arabic + English letters), Flowers & nature, Cute & sparkly. **No Boys/Girls/Everyone labels on the site.**
- **No sound effects.** Keep it simple and fun; "Surprise me" and the 1–5 spot buttons stay.
- Payment today: cash on delivery or bank transfer. Next: Tap or MyFatoorah (KNET, Apple Pay, cards) once the merchant account is approved; plan is a Netlify Function with the secret key in Netlify env vars, never in this repo.
- Buttons must stay clear of Netlify's "Powered by Netlify" badge (bottom-right, ~202×64px) while it is shown.

## Rules when changing the site

1. **Pull before you change anything**: the owner publishes from the admin, so `catalog.json` and `media/` change on GitHub. Fetch `main` and fast-forward first; never overwrite `catalog.json` with an old copy.
2. **Sign commits as the owner's GitHub account**: `wmnj828tmb-ship-it <370764992+wmnj828tmb-ship-it@users.noreply.github.com>`. Other authors were blocked by Netlify as "Unrecognized Git contributor" while the repo was private.
3. Keep both languages in sync: every visible text lives in the `T.en` / `T.ar` dictionaries in `index.html`.
4. After pushing, confirm the deploy reached https://samtcases.com (about a minute) before telling the owner it is live.
5. The repo is **public** for now. No secrets, keys or customer data in it.
6. Never make product claims the owner hasn't confirmed (materials, "handmade", specs).

## Open items (see the business plan for the full list)

- Turn off the Netlify badge, or upgrade Netlify to Personal ($9/month); after upgrading, link GitHub to the Netlify login, then make this repo private again.
- Delete the unused Netlify project `phenomenal-torrone-f3ea8d`.
- Real costs, real sticker/cover photos, delivery fee, final iPhone model list.
- Commercial license + business bank account → Tap / MyFatoorah → add online payments.
- Social media: Instagram first, then TikTok and Snapchat; Higgsfield for ad visuals built from real product photos.

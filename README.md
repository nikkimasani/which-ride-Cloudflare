# Which Ride? (Cloudflare Worker)

One screen to compare Lyft (live), Uber, Waymo and Empower for a trip.

- Static app in `public/`, Lyft price proxy in `src/index.js`, config in `wrangler.jsonc`.
- Deploys with `npx wrangler deploy` (Workers Builds).
- Live Lyft prices: create an app at https://www.lyft.com/developers, then add `LYFT_CLIENT_ID` and `LYFT_CLIENT_SECRET` as secrets on the Worker (Settings → Variables and Secrets). Without them, Lyft becomes a typed-in price.
- Uber has no public price API, and Waymo has none either, so those prices are typed in.

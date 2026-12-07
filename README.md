# Nuba

A fast, private tracker and discovery site, set up for anime with data from [AniList](https://anilist.co). The data source and wording can be swapped, so the same app can track books, games or anything with a catalog. The name comes from *nubatama*, an old poetic word for black.

Nuba doesn't host, embed or link to unofficial copies. "Where to watch" only lists official services.

## What it does

- A home page with shelves, a top list and a release schedule in your own time zone
- Instant, typo-tolerant search ("narto" finds Naruto) with filters, from a local index
- Its own accounts with just a username and password, no email, and your own lists
- Dark and light mode, accent colours and title language
- Works with JavaScript off, so Tor Browser's Safest mode is fine
- Visitors' browsers only ever talk to your server: no outside scripts, fonts, images or analytics

## Run it

Needs Node.js 20.19+.

```bash
npm install
npm run dev        # http://localhost:5173
```

For production, copy `.env.example` to `.env`, set at least `ORIGIN`, then `npm run build` and `npm start`. Accounts and lists are in `data/nuba.db`. Make yourself an admin with `npm run admin -- <username>`.

[docs/DETAILS.md](docs/DETAILS.md) covers admins, hosting as an onion service, swapping the catalog, and security.

Not affiliated with AniList.

## License

MIT

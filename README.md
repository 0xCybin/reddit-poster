# reddit-poster

A personal desktop assistant that submits posts and comments to **my own Reddit account**, at my explicit direction, through the official Reddit Data API.

By [Cybin](https://github.com/0xCybin), the same author as [molt](https://github.com/0xCybin/molt).

## What it is

I write a post or a reply on my PC and this tool submits it through the API instead of me pasting it into the browser. That is the whole product.

- **Single user.** It connects to my account only, authorized by me in my own browser.
- **Human initiated.** Every post and every comment happens because I asked for it, in the moment. Nothing runs unattended, nothing runs on a schedule, nothing is autonomous.
- **Write focused.** It submits my content and reads back only my own submissions and replies to me. It does not browse, search, scrape, or collect anything from anyone.

## How it works

- OAuth2 authorization code flow with a loopback redirect (`http://localhost:8720/callback`), the standard for native desktop apps (RFC 8252). No password is ever stored.
- Requested scopes: `identity`, `submit`, `edit`, `read`.
- The refresh token lives in a local file on my machine and never leaves it.
- Well under 50 API calls on a busy day. The 100 queries per minute free tier limit is never approached.

## Privacy

Nothing is collected about any Reddit user. No Reddit content is stored. No database, no analytics, no third parties. See [PRIVACY.md](PRIVACY.md).

## Status

Awaiting Data API access approval under Reddit's Responsible Builder Policy.

## License

MIT

<p align="center"><img src="icon.png" width="96" height="96" alt="Deckodex"></p>

# Deckodex MCP

Gundam Card Game and Cyberpunk TCG cards, prices, Gundam tournament meta, and your Deckodex collection and decks inside your AI assistant.

Deckodex is a remote [Model Context Protocol](https://modelcontextprotocol.io) server for the [Gundam Card Game](https://deckodex.com/gundam) and [Cyberpunk TCG](https://deckodex.com/cyberpunk). Connect it to Claude, ChatGPT, Cursor, or any MCP client to look up cards, prices, and Gundam meta data, and sign in to work with your own Deckodex collection and decks. Every answer links back to the matching page on [deckodex.com](https://deckodex.com).

> This repository holds the listing metadata (`server.json`). The server is hosted at `https://deckodex.com/mcp`; there is nothing to install.

## Connect

| | |
|---|---|
| **Server URL** | `https://deckodex.com/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | OAuth 2.1 (sign in with your Deckodex account; dynamic client registration + PKCE) |
| **Registry** | [`com.deckodex/deckodex`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.deckodex) |

- **Claude:** Settings → Connectors → Add custom connector → paste `https://deckodex.com/mcp`.
- **ChatGPT:** Settings → Apps & Connectors → Create → paste `https://deckodex.com/mcp`.
- **Cline:** MCP Servers → Remote Servers → add `https://deckodex.com/mcp` (Streamable HTTP), then Authenticate. Details: [llms-install.md](llms-install.md).
- **Cursor:** add `{"mcpServers": {"deckodex": {"url": "https://deckodex.com/mcp"}}}` to `mcp.json`.
- **Other MCP clients:** add a remote Streamable HTTP server with `https://deckodex.com/mcp`.

Setup guide: https://deckodex.com/assistant

## Example prompts

- "What are the top decks in GD06 right now, and what does the best list cost to build?"
- "Search Cyberpunk TCG cards from MS01 with RAM cost 2."
- "Which Gundam meta decks am I closest to building from my collection, and what's missing?"
- "Is Strike Freedom Gundam (GD05-002) going up in price? Show every printing."
- "Check this Cyberpunk TCG decklist for legality and price it."
- "What's my collection worth, and what's the cheapest way to finish GD06 as playsets?"

Prices follow your Deckodex currency preference (TCGplayer USD or CardTrader EUR), with Cardmarket EUR alongside.

## Tools

Tools marked **Gundam & Cyberpunk** accept `game: "cyberpunk"` and default to Gundam when omitted.

| Tool | What it does | Games | Access |
|---|---|---|---|
| `search_cards` | Search the card catalog | Gundam & Cyberpunk | Free |
| `get_card` | Card details, rulings, prices per printing, 30/90-day trends | Gundam & Cyberpunk | Free |
| `validate_deck` | Check a decklist for legality and price it | Gundam & Cyberpunk | Free |
| `market_movers` | Biggest price gainers and losers (7d / 30d) | Gundam & Cyberpunk | Free |
| `price_list` | Most valuable cards overall, by set or rarity | Gundam & Cyberpunk | Free |
| `get_meta` | Tournament tier list for a format | Gundam | Free |
| `get_archetype` | Archetype core cards and top lists | Gundam | Free |
| `get_meta_deck` | Full tournament decklist | Gundam | Free |
| `my_collection` | Your collection and set progress | Gundam & Cyberpunk | Free (sign-in) |
| `my_decks` | Your saved decks and missing cards | Gundam | Free (sign-in) |
| `buildable_meta_decks` | Meta decks you can almost build | Gundam | Free (sign-in) |
| `my_set_completion` | Set completion and cost to finish | Gundam & Cyberpunk | Free (sign-in) |
| `my_collection_value` | Collection value (headline free, full analytics with Pro) | Gundam & Cyberpunk | Free / Pro |
| `best_buys` | Best cards to buy next for meta decks | Gundam & Cyberpunk | Pro |
| `save_deck` | Save a deck to your account | Gundam & Cyberpunk | Pro |
| `update_collection` | Update owned counts | Gundam & Cyberpunk | Pro |
| `add_to_list` | Add cards to your lists | Gundam & Cyberpunk | Pro |

The connector never deletes decks or lists. Disconnect any time in [Deckodex Settings](https://deckodex.com/settings). Pro details: https://deckodex.com/pricing.

## Open Data & REST API

Looking for raw JSON/CSV datasets or TypeScript and Python SDKs instead of MCP? See [deckodex.com/developers](https://deckodex.com/developers) and [`deckodex/tcg-data`](https://github.com/deckodex/tcg-data).

## Privacy & support

- Privacy policy: https://deckodex.com/privacy (see "AI assistant connectors")
- Terms: https://deckodex.com/terms

Deckodex is an unofficial fan-made tool, not affiliated with or endorsed by the publishers of the games it covers.

# MCP setup – Tordasi Élményfalu

## Mi volt a baj az eredeti configgal

| Tétel | Állapot |
|---|---|
| `@automattic/mcp-server-wordpress` | **Nem létezik** az npm-en (HTTP 404). Ez a csomagnév kitalált. |
| `@drausal/gohighlevel-mcp` | Létezik (200 OK). |
| `@modelcontextprotocol/server-gdrive` | Létezik, de a configban Windows-útvonalak (`c:\Users\...`) vannak, amik ebben a Linux-környezetben értelmezhetetlenek. |
| Hálózat | A `tordasielmenyfalu.hu` **nincs benne a környezet egress allowlistjében** → minden kérés 403-mal elhal. |

## A javított WordPress MCP

`mcp-wordpress` (docdyhr) – tiszta WP REST API + Application Password, nem kell
plugin a site-ra. Leellenőrizve: elindul, MCP handshake OK, **71 tool**
(`wp_test_auth`, `wp_list_posts`, `wp_get_site_settings`, `wp_list_media`, stb.).

A `.mcp.json` már ezt használja. Titkot nem tartalmaz: `${VÁLTOZÓ}` behelyettesítéssel
olvassa be a hitelesítést.

## Amit neked kell megtenned

### 1. Engedélyezd a domaint az egress allowlistben  ← ez blokkol most

Ez a session felhőben fut, korlátozott kimenő hálózattal. Jelenleg csak a GitHub és
az npm registry érhető el. A szerver pontos hibaüzenete:

```
Host not in allowlist: tordasielmenyfalu.hu.
Add this host to your network egress settings to allow access.
```

claude.ai/code → Environments → az adott environment → Network access →
vedd fel az allowlistre:

- `tordasielmenyfalu.hu`
- `services.leadconnectorhq.com` (ha a GoHighLevel is kell)

Dokumentáció: https://code.claude.com/docs/en/claude-code-on-the-web

### 2. Add meg a hitelesítést environment variable-ként

Ugyanott, az environment beállításai közt (**ne** ebbe a repóba írd be):

```
WORDPRESS_SITE_URL=https://tordasielmenyfalu.hu
WORDPRESS_USERNAME=<felhasználónév>
WORDPRESS_APP_PASSWORD=<xxxx xxxx xxxx xxxx xxxx xxxx>
```

Lokális futtatáshoz: `cp .env.example .env`, töltsd ki (a `.env` gitignore-olt).

### 3. Indíts új sessiont

A `.mcp.json`-t a Claude Code induláskor olvassa be, és jóváhagyást kér a
projekt-szintű MCP szerverekre. Ellenőrzés: `/mcp`.

## Biztonsági megjegyzések

- **A feltöltött configban szereplő application password és a GHL API token
  ezzel elszivárgott** (chatbe került). Vond vissza őket, és generálj újat:
  - WP: Felhasználók → Profil → Alkalmazásjelszavak → a régi Visszavonása
  - GHL: Settings → Private Integrations → token újragenerálása
  Utána az újakat már csak environment variable-ként add meg.
- A configban `tardosi_marketing_2025` szerepel, miközben a domain `tordasi…`.
  Ha az elírás a felhasználónévben is benne van, a bejelentkezés el fog bukni –
  nézd meg a WP admin felületén.

## Google Drive

Nem tettem be a `.mcp.json`-ba: a `@modelcontextprotocol/server-gdrive` archivált,
és a megadott OAuth-fájlok Windows-útvonalon vannak. Ráadásul ebben a sessionben
**már van natív Google Drive kapcsolat** (keresés, fájlolvasás, feltöltés) – azt
tudom használni külön MCP szerver nélkül.

## Ellenőrzés (a domain engedélyezése után)

```bash
npx -y mcp-wordpress@3.3.32   # majd Claude-ban: "wp_test_auth"
```

Sikeres válasz: `✅ Authentication successful! Connected to: <site neve>`

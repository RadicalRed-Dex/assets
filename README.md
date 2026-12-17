# Radical Dex catalog

The data downloaded by the [Radical Dex](https://github.com/RadicalRed-Dex/radicaldex) app.

- `data.json`: the catalog, without images
- `sprites.bin`: an 8-byte `RDXSPR1` header, then the PNG sprites, end to end; `data.json` gives each sprite as a `[start, length]` range in it, and the size and SHA-256 of the file in `assets.spritePack`
- `data.json.sig`: the Ed25519 signature of `data.json`, which therefore covers `sprites.bin` too; the app refuses a catalog it cannot verify

This content is not licensed and belongs to its respective owners. See [NOTICE.md](NOTICE.md).

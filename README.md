# claude-skill-google-maps-photo-download

A [Claude and agent skill](https://agentskills.io/specification) for google maps photo download, powered by the [Google Maps Photos API](https://apify.com/johnvc/google-maps-photos-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Name a place, paste a Google Maps URL, or search a category and city, and get one row per photo with the full-size image URL, a thumbnail, its gallery position, and a stable photo ID you can de-duplicate on. One run sweeps up to 20 places. Pay per photo returned.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-maps-photo-download
```

The skill lives in the `apify-google-maps-photo-download/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Maps Photos API](https://apify.com/johnvc/google-maps-photos-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)
- Companion skill: [claude-skill-google-street-view-api](https://github.com/johnisanerd/claude-skill-google-street-view-api)

## License

MIT

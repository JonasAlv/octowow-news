# OctoWoW News Mirror

Public, read-only JSON mirror consumed by the OctoWoW Rust launcher.

## Feeds

- [Announcements](news/announcements.json) — latest posts from forum 2.
- [Patch notes](news/patch-notes.json) — latest posts from forum 4.
- [Full announcement](news/full-announcement.json) — current full announcement from forum 35.

The launcher reads the raw files from the repository's default branch:

- https://raw.githubusercontent.com/JonasAlv/octowow-news/main/news/announcements.json
- https://raw.githubusercontent.com/JonasAlv/octowow-news/main/news/patch-notes.json
- https://raw.githubusercontent.com/JonasAlv/octowow-news/main/news/full-announcement.json

## Data format

List feeds use `schema_version`, `updated_at`, and `items`. The full announcement feed uses `schema_version`, `updated_at`, and a nullable `item`. Each item contains:

- `id`: stable forum post/topic identifier as a string.
- `title`: post title.
- `date`: source publication date, preserved as text.
- `body`: excerpt for list feeds or full post text for forum 35.
- `url`: canonical forum topic URL, when available.
- `author`: forum author, when available.

Schemas live in [schema/](schema/). Empty feeds are intentional until an authorized export is published; no sample or fabricated forum posts are included.

## Publishing

The mirror is deliberately data-only. News must be exported from a browser session in which an authorized user can already view the forum, or supplied by an authorized challenge-free feed. Do not automate or defeat the site's anti-bot challenge. The launcher never stores browser cookies or GitHub write credentials.

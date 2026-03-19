# WordPress → Contentful Migration Tool

A Node.js CLI tool that migrates published posts from a WordPress XML export into Contentful as structured `article` entries. It handles image discovery, parallel downloading, asset deduplication, HTML-to-Rich-Text conversion, and entry publishing — all in a single automated pipeline.

> **Disclaimer:** This is an example migration project. There are no SLAs associated with it.

---

## Key Features

- **WordPress XML parsing** — reads the standard WordPress export format (`.xml`) with no database access required
- **Published-only migration** — automatically filters to `status: publish`, skipping drafts and other post types
- **HTML → Markdown → Contentful Rich Text** — converts raw WordPress HTML via Turndown (Markdown) then into Contentful's Rich Text format, with embedded image blocks
- **Parallel image downloading** — fetches all post images concurrently to a local `temp_image/` staging folder
- **Idempotent asset uploads** — checks for existing Contentful assets by original URL before uploading, preventing duplicates on re-runs
- **Contentful content model bootstrapping** — includes a migration script to create the `article` content type via the Contentful CLI
- **Location entry management** — bonus `LocationRepository` for reading and updating Contentful `location` entries with slug data from a master store list

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js (CommonJS) |
| Contentful SDK | `contentful-management` v7, `contentful` v9 |
| Rich Text | `@contentful/rich-text-from-markdown` |
| XML parsing | `xml-reader`, `xml2js`, `fast-xml-parser` |
| HTML → Markdown | `turndown` |
| HTTP requests | `request`, `axios` (image downloads) |
| Utilities | `moment`, `uuid`, `js-base64` |
| Content model migration | Contentful CLI (`contentful migration`) |

---

## Architecture Overview

The project follows a **Repository pattern** with a thin orchestration layer:

```
index.js  (orchestrator)
    │
    ├── WordpressRepository   → parses wordpress.xml into Article domain objects
    ├── ImageRepository       → downloads images to temp_image/ and builds an ImageMap
    └── ContentfulRepository  → uploads assets + creates/publishes article entries
```

**Domain layer** (`domain/`) holds plain data classes:

- `Article` — a single WordPress post, with factory and Rich Text conversion logic
- `ImageMap` — a URL → Contentful asset ID lookup table built during a migration run
- `MapEntry` — one row in the map (original URL, local path, Contentful asset ID)

**Data flow:**

```
wordpress.xml
    └─▶ WordpressRepository.getAllArticles()
            └─▶ Article.fromWordpressNode()  [HTML → Markdown, extract image URLs]
                    └─▶ ContentfulRepository.saveArticle()
                            ├─▶ ImageRepository.downloadImages()  [parallel]
                            ├─▶ ContentfulRepository.saveImage()  [upload + deduplicate]
                            ├─▶ Article.getRTEContent()           [Markdown → Rich Text]
                            └─▶ createEntry() + publishEntry()
```

---

## Getting Started

### Prerequisites

| Requirement | Version |
|---|---|
| Node.js | v14+ (v18+ recommended) |
| npm | v6+ |
| Contentful CLI | Latest (`npm i -g contentful-cli`) |
| Contentful account | Space with Content Management API access |

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-org/ps-cx-wordpress-migration-tool.git
cd ps-cx-wordpress-migration-tool

# 2. Install dependencies
npm install
```

### Environment Setup

This project uses a plain JavaScript config module instead of a `.env` file.

```bash
# Copy the sample config
cp constants_sample.js constants.js
```

Then open `constants.js` and fill in your values:

```js
module.exports = {
  spaceId: 'YOUR_CONTENTFUL_SPACE_ID',
  environment: 'master',                    // or your target environment name
  accessToken: 'YOUR_CONTENTFUL_CMA_TOKEN', // Content Management API token
  wordpressFile: './data/wordpress.xml'     // path to your WordPress export file
}
```

> `constants.js` is listed in `.gitignore` — your credentials will never be committed.

**Where to find your credentials:**

| Value | Location |
|---|---|
| `spaceId` | Contentful web app → Settings → General Settings |
| `accessToken` | Contentful web app → Settings → API Keys → Content Management Tokens |

### Place Your WordPress Export

Export your WordPress site content via **WordPress Admin → Tools → Export → All content**, then save the resulting XML file to:

```
data/wordpress.xml
```

---

## Usage

### Step 1 — Bootstrap the Contentful content type (first run only)

The `article` content type must exist in your Contentful space before migrating content. Run the provided migration script using the Contentful CLI:

```bash
contentful login
contentful space use --space-id YOUR_CONTENTFUL_SPACE_ID
contentful migration contentModels/article.js
```

This creates an `article` content type with the following fields:

| Field | Type | Description |
|---|---|---|
| `name` | Short text | Post title (display field) |
| `id` | Short text | WordPress post slug/ID |
| `content` | Rich Text | Full post body with embedded images |
| `publishedDate` | Date | Original WordPress publish date |

### Step 2 — Run the migration

```bash
node index.js
```

The tool will:
1. Parse `data/wordpress.xml` and extract all **published** posts
2. Download all referenced images to `temp_image/` (created automatically)
3. Upload images to Contentful as assets (skipping any already uploaded)
4. Convert each post's HTML body to Contentful Rich Text
5. Create and publish each article entry in Contentful

Progress and any per-article errors are logged to stdout.

### Re-running safely

The migration is **idempotent for images** — if you re-run the tool, existing Contentful assets are detected by their original URL (stored in the asset `description` field) and reused rather than re-uploaded. Article entries are always created fresh on each run, so avoid re-running unless you have cleaned up previously created entries.

---

## Project Structure

```
ps-cx-wordpress-migration-tool/
├── index.js                  # Entry point — orchestrates the full migration
├── constants.js              # Your local config (gitignored, created from sample)
├── constants_sample.js       # Config template — copy to constants.js
│
├── contentModels/
│   └── article.js            # Contentful CLI migration script — creates article content type
│
├── domain/
│   ├── Article.js            # WordPress post model; HTML→Markdown→RTE conversion
│   ├── ImageMap.js           # URL → Contentful asset ID lookup table
│   └── MapEntry.js           # Single image record (URL, local path, asset ID)
│
├── repositories/
│   ├── WordpressRepository.js    # Parses WordPress XML export into Article objects
│   ├── ImageRepository.js        # Downloads images; builds ImageMap
│   ├── ContentfulRepository.js   # Uploads assets; creates + publishes article entries
│   └── LocationRepository.js     # Reads/updates Contentful location entries (bonus utility)
│
├── data/
│   └── wordpress.xml         # WordPress export file (you provide this)
│
├── masterlist.json           # Store/clinic reference dataset for location updates
│
├── temp_image/               # Auto-created; holds downloaded images during a run (gitignored)
├── package.json
└── .gitignore
```

---

## Testing

There is no automated test suite in this project. To verify a migration:

1. Run the tool against a **non-production Contentful environment** (create one via Settings → Environments).
2. Update `constants.js` to point `environment` at your test environment name.
3. Check the Contentful web app to confirm entries and assets were created correctly.
4. Review stdout for any per-article errors.

---

## Known Limitations

- **Articles without images are skipped** — `saveArticle` only creates a Contentful entry when the post contains at least one image. Posts with no images are silently dropped.
- **No article deduplication** — re-running the migration will create duplicate article entries (image deduplication is handled, but entry deduplication is not).
- **No temp image cleanup** — the `temp_image/` directory is not cleared between runs. Manual cleanup may be needed for large migrations.
- **CMA rate limits** — for very large exports (thousands of posts), Contentful's CMA rate limits may cause errors. Consider adding retry logic or batching for production-scale use.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository and create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. **Make your changes** and ensure the migration still runs cleanly against a test Contentful environment.
3. **Commit** with a descriptive message following [Conventional Commits](https://www.conventionalcommits.org/) style:
   ```bash
   git commit -m "feat: add retry logic for CMA rate limit errors"
   ```
4. **Open a Pull Request** against `main` with a clear description of the change and why it's needed.

### Ideas for contribution

- Add article entry deduplication (check by `id` field before creating)
- Add cleanup of `temp_image/` after a successful run
- Support articles without images
- Add retry/backoff logic for Contentful API rate limits
- Add a dry-run mode that validates the XML without writing to Contentful

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

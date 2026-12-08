# webcrawler

A concurrent web crawler written in Go. It starts at a base URL, follows internal links up to a page limit, and writes a JSON report of the crawled pages.

## Usage

```bash
go run . <baseURL> <maxConcurrency> <maxPages>
```

Example:

```bash
go run . https://example.com 5 50
```

Or build a binary:

```bash
go build -o crawler .
./crawler https://example.com 5 50
```

Arguments:

| Argument         | Description                                     |
| ---------------- | ----------------------------------------------- |
| `baseURL`        | Starting URL to crawl                           |
| `maxConcurrency` | Maximum number of pages crawled at the same time |
| `maxPages`       | Maximum number of pages to crawl                |

## Output

Results are written to `report.json` in the current directory, sorted by URL:

```json
[
  {
    "url": "https://example.com",
    "heading": "Example Domain",
    "first_paragraph": "This domain is for use in illustrative examples...",
    "outgoing_links": ["https://example.com/about"],
    "image_urls": ["https://example.com/logo.png"]
  }
]
```

For each page the crawler extracts:

- the first `h1` (or `h2`) heading
- the first paragraph inside `main`, falling back to the first paragraph on the page
- absolute outgoing links (`<a href>`)
- absolute image URLs (`<img src>`)

## How it works

- URLs are normalized (scheme and query dropped, lowercased, trailing slash trimmed) so each page is visited once.
- Each page is crawled in its own goroutine; a buffered channel caps concurrency at `maxConcurrency`.
- Links to other hostnames are ignored, and crawling stops once `maxPages` pages have been queued.
- Non-HTML responses and HTTP errors are skipped.

## Tests

```bash
go test ./...
```

## Project layout

| File                       | Purpose                                    |
| -------------------------- | ------------------------------------------ |
| `main.go`                  | CLI entry point and argument validation    |
| `configure.go`             | Crawler state and shared configuration     |
| `crawl_page.go`            | Recursive concurrent crawl logic           |
| `get_html.go`              | Fetches and validates HTML                 |
| `extract_page_data.go`     | Collects heading, paragraph, links, images |
| `get_content.go`           | Heading and paragraph extraction helpers   |
| `get_urls_from_html.go`    | Extracts and resolves links                |
| `get_images_from_html.go`  | Extracts and resolves image URLs           |
| `normalize_url.go`         | URL normalization                          |
| `json_report.go`           | Writes the JSON report                     |

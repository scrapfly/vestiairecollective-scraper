<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-vestiairecollective"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Vestiaire Collective Scraper for Python. Resale listings and search." width="100%">
  </picture></a>
</p>

# Vestiaire Collective Scraper for Python

Use `scrape_search` with a results URL that includes your brand or size filters. Send item URLs to `scrape_products` for a closer look.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-vestiairecollective) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/vestiairecollective-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [vestiairecollective.py](vestiairecollective.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_products` | `urls` | None |
| `scrape_search` | `url` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_search`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "integer"},
      "name": {"type": "string"},
      "description": {"type": "string"},
      "country": {"type": "string"},
      "likes": {"type": "integer"},
      "link": {"type": "string"},
      "pictures": {"type": "array", "items": {"type": "string"}},
      "price": {
        "type": "object",
        "properties": {"cents": {"type": "integer"}, "currency": {"type": "string"}}
      },
      "seller": {
        "type": "object",
        "properties": {
          "id": {"type": "integer"},
          "firstname": {"type": "string"},
          "badge": {"type": "string"},
          "picture": {"type": "string"},
          "isOfficialStore": {"type": "boolean"}
        }
      },
      "sold": {"type": "boolean"},
      "stock": {"type": "boolean"},
      "shouldBeGone": {"type": "boolean"},
      "createdAt": {"type": "integer"},
      "universeId": {"type": "integer"},
      "dutyFree": {"type": "boolean"}
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · id, type, name, price</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "type": {"type": "string"},
      "name": {"type": "string"},
      "price": {
        "type": "object",
        "properties": {
          "currency": {"type": "string"},
          "cents": {"type": "integer"},
          "formatted": {"type": "string"}
        }
      },
      "description": {"type": "string"},
      "likeCount": {"type": "integer"},
      "path": {"type": "string"},
      "measurementFormatted": {"type": "string"},
      "unit": {"type": "string"},
      "metadata": {
        "type": "object",
        "properties": {
          "title": {"type": "string"},
          "description": {"type": "string"},
          "keywords": {"type": "string"}
        }
      },
      "warehouse": {
        "type": "object",
        "properties": {"name": {"type": "string"}, "localizedName": {"type": "string"}}
      },
      "brand": {
        "type": "object",
        "properties": {
          "id": {"type": "string"},
          "type": {"type": "string"},
          "name": {"type": "string"},
          "localizedName": {"type": "string"}
        }
      }
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/vestiairecollective-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)

<p align="center">
  <a href="https://scrapfly.io/scrapers/bestbuy"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Best Buy Scraper for Python. Products, search and reviews." width="100%">
  </picture></a>
</p>

# Best Buy Scraper for Python

Use `scrape_search` to find products and `scrape_products` to read their pages. Reviews use the SKU, which you can pass to `scrape_reviews`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-bestbuy-product-offer-and-review-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/bestbuy-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [bestbuy.py](bestbuy.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_products` | `urls` | `max_review_pages` |
| `scrape_reviews` | `skuid` | `max_pages` |
| `scrape_search` | `search_query` | `sort`, `max_pages` |
| `scrape_sitemaps` | `url` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_search '{"search_query": "SEARCH_QUERY", "max_pages": 1}'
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
      "name": {"type": ["string", "null"]},
      "link": {"type": ["string", "null"]},
      "images": {"type": "array", "items": {"type": "string"}},
      "sku": {"type": "string"},
      "price": {"type": "string"},
      "original_price": {"type": ["string", "null"]},
      "rating": {"type": ["string", "null"]},
      "rating_count": {"type": ["integer", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · product-info, product-features, buying-options, product-faq</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product-info": {
        "type": "object",
        "properties": {
          "brand": {"type": "string"},
          "skuId": {"type": "string"},
          "whatItIs": {"type": "array", "items": {"type": "string"}}
        }
      },
      "product-features": {
        "type": ["array", "null"],
        "items": {
          "type": "object",
          "properties": {
            "description": {"type": "string"},
            "sequence": {"type": "integer"}
          }
        }
      },
      "buying-options": {
        "type": ["array", "null"],
        "items": {
          "type": "object",
          "properties": {
            "__typename": {"type": "string"},
            "description": {"type": "string"},
            "product": {
              "type": "object",
              "properties": {
                "brand": {"type": "string"},
                "skuId": {"type": "string"},
                "price": {"type": "object"}
              }
            }
          }
        }
      },
      "product-faq": {
        "type": ["object", "null"],
        "properties": {
          "results": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "id": {"type": "string"},
                "title": {"type": "string"},
                "userNickname": {"type": ["string", "null"]}
              }
            }
          }
        }
      },
      "product_reviews": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "id": {"type": "string"},
            "topicType": {"type": "string"},
            "rating": {"type": "integer"},
            "title": {"type": "string"},
            "text": {"type": "string"},
            "author": {"type": ["string", "null"]}
          }
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_reviews</code> · id, topicType, rating, title</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "topicType": {"type": "string"},
      "rating": {"type": "integer"},
      "title": {"type": "string"},
      "text": {"type": "string"},
      "author": {"type": ["string", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_sitemaps</code> · sitemap URLs</summary>

URLs from the requested sitemap.

```json
{"type": "array", "items": {"type": "string"}}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/bestbuy-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)

# freelanceScraper1

A Selenium bot that picks SEO focus keywords for WooCommerce products.

This was my first paid freelance job. The client had around 800 products in WordPress. Optimizing each one by hand would have been painful.

## What it does

For every product, the bot:

1. Opens the product in the WordPress admin.
2. Reads the product name.
3. Types each keyword candidate into Rank Math.
4. Reads the SEO score for each candidate.
5. Saves the product with the best scoring keyword.
6. Removes the product link from the to-do list.

Step 6 means an interrupted run can be restarted. Finished products are not processed again.

## Keyword candidates

Every run of neighbouring words in the product name is tested. Longer phrases go first.

For `STIHL elektrischer Rasenmäher`:

```
STIHL elektrischer Rasenmäher
STIHL elektrischer
elektrischer Rasenmäher
STIHL
elektrischer
Rasenmäher
```

A name with `n` words gives `n * (n + 1) / 2` candidates. A new keyword only wins if it beats the current score.

## Project layout

| File | Purpose |
| --- | --- |
| `base.py` | Starts Firefox and logs into WordPress |
| `get_produkt_links.py` | Collects product edit links into `all_links.txt` |
| `crawler.py` | Tests keywords and saves the best one |
| `paths.py` | URLs, XPaths and CSS selectors |

## Setup

You need Python 3, Firefox, and a WordPress shop using WooCommerce and Rank Math.

```bash
pip install selenium
```

Create a `credentials.py` next to the scripts. Never commit it.

```python
email = "you@example.com"
pw = "your-password"
```

## Usage

```bash
python get_produkt_links.py   # build all_links.txt
python crawler.py             # optimize every product in it
```

## Limitations

This is a one-off script, built for a single shop.

- It was written against the shop as it looked back then. Newer WordPress or Rank Math versions may need new selectors.
- URLs and selectors are hardcoded. Another shop needs changes in `paths.py` and `get_produkt_links.py`.
- The link collector reads exactly six result pages.
- Waits are fixed `sleep` calls. Some retry loops never give up.
- The bot changes live products. Back up the shop first.

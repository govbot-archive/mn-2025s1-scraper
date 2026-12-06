# Minnesota legislature: 2025, First Special Session, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of the one OpenStates scrape of this finished
session, run on 2026-12-05 after the session had ended. It is not the data most people want:
**for the bills, votes and text, use [`govbot-archive/mn-2025s1`](https://github.com/govbot-archive/mn-2025s1)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/mn-2025s1/blob/HEAD/PROVENANCE.md) says how the
scrape was run, formatted and checked.

## What this repo is
- The scrape: run [47568576251](https://github.com/govbot-archive/mn-2025s1-scraper/actions/runs/47568576251), 2026-12-05, on Govbot's home runner (Ida): OpenStates' `mn` scraper, `bills`. Its output is commit [`1ef1a346`](https://github.com/govbot-archive/mn-2025s1-scraper/tree/1ef1a346c17866030536330ebe242017d6f4d23d); nothing was scraped after it.
- It was `govbot-openstates-scrapers/mn-2025s1-scraper` until 2026-12-06, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/mn/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrape (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).

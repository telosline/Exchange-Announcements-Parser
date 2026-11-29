# Exchange Announcements Parser

An n8n workflow that reads new announcements from OKX, Bybit and Binance, uses Gemini to turn each one into structured data (type, assets, pairs, the time something changes), stores everything in a data table and sends the urgent ones to Telegram.

It is built for the kind of person who has to know about a delisting, a wallet suspension or a network upgrade before users start asking about it: trading operations, market monitoring, support.

## What it does

![Workflow in n8n](screenshots/n8n_workflow.png)

Every 30 minutes:

1. Pulls the latest announcement lists from three public endpoints (no API keys).
2. Brings them into one shape and drops anything already in the table.
3. Skips the model for promo categories and for posts older than 48 hours. They are still stored, just without extraction. This also stops the first run from sending a flood of old alerts.
4. Fetches the full article text. Each exchange serves it differently: Binance as a JSON node tree, OKX as an HTML page, Bybit as a Next.js page with the article inside `__NEXT_DATA__`.
5. Gemini extracts:
   - `category`: one of 11 types (listing, delisting, deposit_withdrawal, network_change, maintenance, trading_rule_change, api_update, corporate_action, product_launch, campaign, other)
   - `assets`: base tickers only (ETC for ETCUSD, DIS for DISUSDT)
   - `pairs`: symbols as written
   - `effective_at`: the earliest written time something changes, in UTC
   - `action` and `summary`: short text for a human
6. A plain rule, not the model, decides what is urgent: delisting, deposit/withdrawal, network change or maintenance that happens within the next 72 hours (or has no stated time).
7. Urgent items go to Telegram with the time, assets, what changes and a link.

A real alert, sent by the workflow on 29 Nov 2026 for a live Bybit announcement:

```
Bybit | delisting
Delisting of ETCUSD, APTUSD & OPUSD Inverse Perpetual Contracts

When: 2026-12-02 09:00 UTC
Assets: ETC, APT, OP
What changes: Delist ETCUSD, APTUSD, and OPUSD Inverse Perpetual Contracts and close all open positions.

Open announcement
```

![Telegram alerts](screenshots/telegram_alert.png)

## Evaluation

The workflow has a second trigger, **Run Evaluation**, that runs 50 real announcements through the same nodes and scores the result against hand-written labels.

- 15 OKX, 15 Bybit, 20 Binance, picked across categories (listings, delistings, migrations, wallet changes, maintenance, API updates, dividends on tokenized stocks, promos).
- The article text is fetched live during the evaluation, so it also tests fetching and text extraction, not only the model.
- Labels are in [`data/eval_set.csv`](data/eval_set.csv). They were written from the article text and reviewed by hand.
- Where an announcement honestly fits two categories (a token migration that also delists the old ticker), the label has an accepted alternative.
- For assets, each required asset can have alternatives (`BABY1|BABY`), and some extra tickers are allowed if the model names them (the new ticker in a migration).
- `effective_at` must match to the minute.

| Run | Category | Assets | Time | All three |
|---|---|---|---|---|
| 1, first prompt | 100% | 98% | 84% | 84% |
| 2, after one prompt fix | 98% | 100% | 96% | 94% |

What changed between the runs: in run 1, all 8 time errors were the same mistake. On "now live" posts and on lines like "with immediate effect", the model filled in the publication time instead of the time written in the text. I added one rule to the prompt: words like "now" or "immediately" are not a time, and the publication time is never used. I also added "do not list the currency that rewards are paid in", after one promo came back with USDT as an asset.

To be clear about it: run 2 is on the same 50 cases that showed the problem, so it is not an unseen test. The fixes are general rules, not per-case patches, but the honest number for new data is probably somewhere between the two runs.

Errors left in run 2:

- **A08 (OKX)**: the text says "Listing time: 11:00 UTC on May 13", the model returned no time.
- **A32 (Binance)**: tokenized stocks added as collateral, labelled `trading_rule_change`, the model said `listing`.
- **A38 (Binance)**: no time anywhere in the text, only a date in the title. The model returned that date with `00:00`.

Full per-case results: [`results/`](results).

## Setup

1. Import `workflows/exchange_announcements_parser.json` into n8n.
2. Create a data table `announcements` with these columns:
   - `ext_key`, `source`, `title`, `url`, `source_category`, `status`, `skip_reason`
   - `category`, `assets`, `pairs`, `effective_at`, `action`, `summary`
   - `published_at` (date)
   - `urgent` (boolean)
3. Add credentials:
   - Google Gemini on **Gemini Chat Model**.
   - Telegram bot on **Send Alert**.
   - Replace `YOUR_TELEGRAM_CHAT_ID`.
4. Optional: import `workflows/error_handler.json` and set it as the error workflow, so a broken run sends a Telegram message.
5. Click **Run Evaluation** to check your setup, then **Run Now** once to fill the table with what is already published.
6. Publish to start the 30-minute schedule.

Keys stay in n8n credentials. Nothing secret is in the exported JSON.

## Design notes

- **The model extracts, rules decide.** Urgency is a few lines of code on top of the extracted category and time. This is easy to check and easy to change, and a wrong guess by the model can not invent an urgent alert out of a promo.
- **Bad output does not stop the run.** If the model call fails or the article does not load, the announcement is stored with status `model_failed` or `fetch_failed` instead of breaking the workflow.
- **The announcement is treated as data.** The prompt tells the model to ignore any instructions inside the text.
- **Rate limits.** Up to 15 new announcements per run, fetched 2 at a time and sent to the model 3 at a time. Anything over 15 is picked up on the next run, because it is still not in the table.

## Limitations

- These are public website endpoints, not official APIs (except Bybit's). The Binance one is undocumented and any of them can change without notice.
- English pages only.
- 50 labelled cases is enough to find patterns of errors, not to give a precise accuracy number.
- Gemini at temperature 0 is still not fully deterministic, so two runs on the same data can differ by a case or two.
- One `effective_at` per announcement. A listing with deposits at 02:00, trading at 12:00 and withdrawals at 14:00 gets 02:00, the first change. The rest is in `action` and in the link.

## Files

```
workflows/exchange_announcements_parser.json   main workflow
workflows/error_handler.json                   optional error alert
data/eval_set.csv                               50 labelled announcements
results/eval_run_1_before_prompt_fix.csv
results/eval_run_2_after_prompt_fix.csv
results/extractions_run_2.csv                   full model output for run 2
screenshots/n8n_workflow.png                    the workflow in the n8n editor
screenshots/telegram_alert.png                  real alerts in Telegram
```

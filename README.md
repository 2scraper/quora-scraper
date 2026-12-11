# Quora Scraper — Answers, Upvotes and Views in Python

[![release](https://img.shields.io/github/v/release/2scraper/quora-scraper?sort=semver)](https://github.com/2scraper/quora-scraper/releases)
[![tests](https://github.com/2scraper/quora-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/quora-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/quora-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/quora-scraper/actions/workflows/canary.yml)
[![python](https://img.shields.io/badge/python-3.9%20%E2%80%93%203.12-blue)](pyproject.toml)
[![licence](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/engines-Playwright%20%7C%20Selenium%20%7C%20pyppeteer-lightgrey)](#engines)
[![runs without an account](https://img.shields.io/badge/runs%20without-an%20account-brightgreen)](#do-you-need-any-of-the-paid-products)

**Quora scraper** — an open-source (MIT) Python tool that reads Quora question pages, topic feeds and profiles on all twenty-four of its language sites, and writes one row per answer — author, text and, from question and profile pages, upvotes, views and creation time — to JSON or CSV. On 2026-09-15 a datacentre address with no key and no proxy was served the full feed on eight of the first fourteen fetches, and everything after that from the same address was challenged, so the request rate per address is the limit. Use it to build a dataset of answers to a question or by one author, or compare two runs with `diff_runs.py`.

Scrapes **Quora answers** — off a topic feed, a question page or a profile —
into JSON or CSV with a stable column schema, a run-metadata sidecar, and
exit codes that tell "blocked" from "empty" from "partial".

Works on all twenty-four of Quora's language sites, which are twenty-four
different catalogues: `www.quora.com` plus `es.`, `fr.`, `de.`, `it.`, `jp.`,
`id.`, `pt.`, `hi.`, `nl.`, `da.`, `fi.`, `no.`, `sv.`, `mr.`, `bn.`, `ta.`,
`ar.`, `he.`, `gu.`, `kn.`, `ml.`, `te.` and `pl.quora.com`.

> **Read this first if you only read one thing.**
> **Which URL you point it at decides what you get back**, and the difference
> is not cosmetic. Quora renders none of its content on the server; what it
> *does* send is its own GraphQL results, inlined into the page — and only
> some page kinds carry the answers.
>
> | you ask for | rows | upvotes, views, created_at, full text |
> |---|---|---|
> | a **question** page | its answers | **yes, on the rows the inlined payload covers** — 2–3% of a browser run's rows on the 2026-12-07 canary; the rest are read off cards |
> | a **profile** | that author's answers | **yes**, for the ones the payload covers |
> | a **topic** feed | the topic's answers | **no** — card only, body truncated to 3 lines. **No verified working path since 2026-11-23**: see [Requirements and access](#requirements-and-access) |
>
> A topic page's answers arrive over a later XHR, so its inlined payload holds
> **0 answer objects** (measured, two topic captures in two languages). The
> `data_source` column on every row says which view built it, and the run
> says so at startup.

---

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9–3.12; Playwright is the primary engine, Selenium or pyppeteer the alternatives, one engine per virtualenv. The browser is visible by default: on a server with no display, run under `xvfb-run` |
| Coverage | Quora question pages, topic feeds and profiles, as an anonymous reader sees them, on the twenty-four language sites: one row per answer. Upvotes, views, creation time and full text only on rows the inlined payload covers (see the table above and [2](#2-a-topic-run-has-no-upvotes-views-or-creation-times)) |
| Required for the documented scenario | **Question pages: nothing paid.** On 2026-12-11 one datacentre address, no proxy, no key, was served a question page (exit 0) — but that session was given 6 of the question's 255 answers (see [4](#4-how-many-answers-you-get-is-decided-at-load-not-by-scrolling)). **Topic feeds: no verified working path since 2026-11-23.** A Cloudflare challenge refused them from a datacentre address (2026-12-11) and through a residential proxy (the weekly canary on 2026-11-23, 11-30 and 12-07) |
| Optional: residential proxies | Spread the request rate across addresses. Through a 2Captcha residential exit a question page returned 263 rows, complete, on 2026-12-07; the same exit did not get a topic feed past the challenge on the three canaries above |
| Optional: 2Captcha Scraping Browser API | A remote browser over `--cdp-endpoint` (Playwright and pyppeteer). **Not measured against this repo in the 2026-12 pass**, so whether it is served a topic feed is not verified |
| Optional: Scraper API | A question's answers in one request, every row payload-backed ($0.0005, measured 2026-09-15); returns no answers on a topic URL. Not re-measured since |
| Optional: captcha solving, fingerprints | This repo does not attempt a solve on Quora's challenge (see [3](#3-the-block-is-cloudflare-and-the-addresss-recent-rate-is-what-decides)), so captcha solving buys nothing here today; a fingerprint is a separate subscription |
| Measured | Free runs on 2026-12-11 and the weekly canary on 2026-12-07, both at `c4cac46`; the topic refusal also on the canaries of 2026-11-23 and 2026-11-30. See [Verification](#verification) |

---

## Install and run

```bash
git clone https://github.com/2scraper/quora-scraper && cd quora-scraper
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium

python3 playwright_scraper.py \
  --url "https://www.quora.com/What-is-machine-learning-4" \
  --pages 3 --out ml
```

That writes `ml.json`, `ml.csv` and `ml.meta.json`.

`chromium`, not `chrome` — and unlike a sibling repo in this family that is
not a compromise. See [below](#do-you-need-any-of-the-paid-products).

**Install exactly one engine.** The three engines' pins are mutually
unsatisfiable (`playwright` and `pyppeteer` disagree on `pyee`; `pyppeteer`
and `selenium` on `urllib3`). Use a virtualenv per engine if you need more
than one.

---

## The six things that will surprise you

### 1. `--pages` counts scroll batches, not addresses

Quora has **no per-page URL in any mode**. There is no `link[rel=next]`, no
pagination control, no numbered anchors — and `?page=2` does not fail. It is
ignored, and the feed comes back with its first items again.

That is the dangerous part. A scraper built on the obvious convention would
fetch `?page=2`, find no answer it had not already seen, conclude the listing
was exhausted and report a **complete** run holding one batch. So:

- a "page" here is **one settled scroll batch**;
- the listing ends when a batch adds no `sku` the run has not already seen;
- **`--concurrency` above 1 is ignored, with a warning that gives the
  reason.** The run continues with one worker. Batch 5 exists only inside
  the browser that scrolled through batches 1-4; there is nothing to hand a
  second worker. Run several topics in parallel instead, one process each.

Each batch re-parses the whole feed, so `rows_new_per_batch` in the sidecar is
the number worth reading rather than the raw per-batch count.

### 2. A topic run has no upvotes, views or creation times

Not a bug and not a threshold — it is what the site sends. On a topic page:

```
inline GraphQL payloads in the served HTML   3
Answer objects in them                       0
```

against a question page's 16 payloads carrying 5 answers with their numeric
ids, full text, `numUpvotes`, `numViews`, `numShares` and an
epoch-microsecond `creationTime`.

So `upvotes`, `views`, `shares`, `comments`, `created_at`, `answer_id` and
`question_id` are **null on every topic row**, and `text` there is what the
card rendered — which Quora truncates to three lines. `text_chars` makes that
visible at a glance and `data_source` says which view built the row.

**If you want the counts, point it at a question or a profile.**

### 3. The block is Cloudflare, and the address's recent rate is what decides

What a refusal looks like: HTTP 403, `cf-mitigated: challenge`,
`<title>Just a moment...</title>`, about 6 KB of body, and `cType: 'managed'`
in the challenge's own config.

Measured 2026-09-15, one DATACENTRE address (a netcup host in Nuremberg),
about forty-five fetches over three hours:

| window | fetches | served | challenged |
|---|---|---|---|
| first ~20 minutes | 14 | 8 | 6 |
| everything after | ~30 | **0** | **all of them** |

Three things follow:

- **A rested address recovers.** Early in that window the same URL that
  answered 403 answered 200 with the full feed on the next attempt about a
  minute later, from the same address and the same browser. So the first
  thing to try is `--retries 4 --retry-delay 40`.
- **A busy address does not, and it does not recover quickly.** After about
  thirty fetches every subsequent attempt was challenged, and a **45-minute
  rest did not clear it** — nine further attempts across the next twenty
  minutes were all refused. Nothing about that address changed except how
  much it had been fetching.
- **The score follows the ADDRESS, not the language site.** `es.quora.com`
  refused the same address at the same moment `www.quora.com` did, with three
  attempts each. Switching hosts is not a way around it.

So `--delay` is the cheapest lever, `--proxy-file` is the one that scales, and
"it worked an hour ago" is not evidence that it will work now.

**Topic feeds since 2026-11-23 do not fit that picture.** The weekly canary
fetches one question page and one topic feed through the same residential
proxy exit, a few fetches a week. Its question page was served in full each
time, and its topic feed was challenged on every attempt on 2026-11-23,
2026-11-30 and 2026-12-07 (3 attempts each, exit 3,
`stop_reason: blocked_cloudflare`); a datacentre address with no proxy got the
same answer on 2026-12-11. So for topic feeds the request rate is not shown
to be what decides, and neither `--delay` nor a residential proxy is a
verified way through today.

And one thing that follows for your wallet, stated precisely because it
decides whether a 2Captcha key would help you here. A **managed** challenge
carries no sitekey **in the markup** — 0 `data-sitekey` attributes and 0
Turnstile iframes on the one measured. That is a fact about the markup and
not about the challenge: Cloudflare passes `sitekey`, `action`, `cData` and
`chlPageData` to `turnstile.render()` once and keeps nothing, so no static
read of the HTML can build a solvable task, however careful it is. Those
arguments can be captured with an init script installed on the context before
any page script runs, and 2Captcha solves what comes out as
`TurnstileTaskProxyless`.

**This repo does not implement that interception.** The reason is the
measurement above rather than any limit of the solver: what gates this site
is the address's recent request RATE, so a solved challenge buys one page
from an address that is about to be challenged again, while `--delay` and
`--proxy-file` change the thing actually being measured. So this scraper
never attempts a solve on a challenge and never charges you for one. If you
need the interception on a site where a token is worth buying,
`foodpanda-scraper` in this family implements it.

If a run exits 3, the interstitial is saved beside your output as
`<out>_page<N>_debug.html` with a screenshot next to it.

### 4. How many answers you get is decided at LOAD, not by scrolling

Four loads of the same question URL, minutes apart, same machine, same
browser build:

| | | | |
|---|---|---|---|
| cards at first paint | 5 | 13 | 5 |
| after scrolling to the bottom and waiting 20s | 5 | 13 | **259** |

In the short sessions the scroll worked — `scrollY` reached the document's end
and stayed there — and Quora simply never fetched more. So a run that comes
back with six rows out of a question's stated 253 is **not** a broken scroll,
and no amount of extra patience will fix it.

**Re-run it.** A fresh browser re-rolls the variant. The run warns when it
sees this, rather than quietly reporting a short result as a complete one.

### 5. A Space or a Quora Session answer lives on its own subdomain

Four of one profile's eighteen answer permalinks were on
`{session}.quora.com`, with **no `/answer/` segment at all** — which is the
same URL shape as a question page on `www`. That is why the card anchor here
is Quora's own `a.answer_timestamp` class rather than a URL pattern: no
pattern can tell those two apart.

On such a host the permalink is the question's path plus a per-answer suffix,
and Quora's own payload reports a *third* value again:

```
permaUrl       …quora.com/How-important-is-…-in-Machine-Learning-1
question.url   …quora.com/How-important-is-…-in-Machine-Learning
question.slug  How-important-is-…-in-Machine-Learning-5
```

So `question_url` is exact when the payload reached the row and is the
permalink itself otherwise — a stated approximation rather than a guess
dressed up as a reading.

### 6. Traps that look like bugs

- **`answer_count` is much larger than the rows you got.** One question page
  renders twelve answers and reports 253. That is Quora rendering a fraction
  and extending it on scroll, not a gap this run failed to close — which is
  why it sits beside the row count in the sidecar rather than being
  subtracted from it.
- **`author_credential` is null on some rows.** 28 of 30, 27 of 30, 14 of 18
  and 10 of 13 across four captures. The gap is authors who have not written
  one.
- **`date_text` is a display string, never a date.** "Aug 14", "2y",
  "3 años" — in the page's own language, and "2y" cannot be resolved to a
  day. `created_at` is the real timestamp and comes only from the payload.
- **`language` is null on a Space or Session row.** Those hosts are not
  language sites, and their language is whatever their writers use.
- **A run that finds nothing writes nothing**, so a bad run cannot overwrite
  last night's good file. `--allow-empty` is the opt-out: it writes the
  empty file, and the exit code still says why there were no rows (4 for a
  genuinely empty feed, 3 for a block, 5 for a run that never got its
  content).

---

## Output

One row per answer. Same columns in JSON and CSV, same order.

```json
{
  "source": "www.quora.com",
  "scraped_at": "2026-09-15T09:14:02.881293+00:00",
  "url": "https://www.quora.com/What-is-machine-learning-4/answer/Someone-1",
  "sku": "www.quora.com/What-is-machine-learning-4/answer/Someone-1",
  "title": "What is machine learning?",
  "question_url": "https://www.quora.com/What-is-machine-learning-4",
  "question_id": "4256391",
  "answer_id": "1477743744691014",
  "answer_count": 253,
  "author": "Someone",
  "author_url": "https://www.quora.com/profile/Someone-1",
  "author_credential": "former Data Scientist at a large company",
  "author_is_verified": false,
  "text": "Hey, future ML engineers!! …",
  "text_chars": 2150,
  "upvotes": 125,
  "views": 1733,
  "shares": 0,
  "comments": 2,
  "created_at": "2024-03-07T08:31:46.062197Z",
  "updated_at": null,
  "date_text": "2y",
  "is_machine_answer": false,
  "is_translated": false,
  "language": "en",
  "category": "What-is-machine-learning-4",
  "mode": "question",
  "data_source": "dom+inline",
  "page": 1,
  "position": 3
}
```

`sample_output.json` and `sample_output.csv` are cut from a real run.

**There is no `price`, `currency`, `rating` or `in_stock` column**, unlike the
rest of this scraper family. Quora has none of those things, and six columns
null on every row of every run of every mode is worse than six missing ones.
`upvotes` is a count rather than a score and is not written under `rating`.

### Exit codes

| code | meaning |
|---|---|
| 0 | rows written |
| 1 | crash |
| 2 | bad usage |
| 3 | blocked — Cloudflare's challenge survived the retries |
| 4 | ran fine, the site served the feed, and it held nothing |
| 5 | the content was never obtained: a remote API error, a navigation timeout, a dead proxy, a proxy that refused the credential or the balance before the run began (`stop_reason: proxy_auth_failed` / `proxy_balance_exhausted`), the proxy budget spent before any row (`proxy_budget_exceeded`), a refused batch, an address that answered 404, or a page that held answers and parsed to none (`stop_reason: parser_found_nothing`, a parser bug rather than an empty feed) |
| 6 | partial — see `stop_reason` in the sidecar (`proxy_budget_exceeded` when `--proxy-budget-mb` stopped it) |

`<out>.meta.json` records `status`, `stop_reason`, which batches failed *by
number*, the scroll trace, `rows_new_per_batch`, `answers_available` and
`inline_payload_rows`. A **failed** run writes no sidecar, so a `"failed"`
file can never sit beside good data. The one exception is a run the proxy
pre-check stopped: it writes `<out>.latest_attempt.meta.json`, a separate
file, and leaves `<out>.meta.json` alone. A run through a local proxy
always writes that file too, with its proxy traffic, rows or not.

### Diffing two runs

```bash
python3 diff_runs.py --old ml.2026-09-01.json --new ml.2026-09-08.json
```

Keyed on `sku`. The bucket to know about here is **`source_changed`**: a topic
row has null counts and the same answer read off its question page has real
ones, so diffing the two would report every counter as having appeared from
nowhere. That goes in its own bucket and `--fail-on-change` ignores it.

`--price-tolerance-pct` keeps the family's name and here means a COUNT
tolerance. Unlike in most of this family it has a real use: Quora's view and
upvote counts are live, so a monitor watching for an answer taking off wants
a threshold — while one watching for an edit wants `text_chars`, which the
tolerance never absorbs.

---

## Engines

| script | driver | notes |
|---|---|---|
| `playwright_scraper.py` | Playwright | **primary.** The only one with `--fingerprint` and `--locale`. |
| `selenium_scraper.py` | Selenium + chromedriver | Cannot authenticate a proxy, and cannot use an authenticated CDP endpoint. |
| `puppeteer_scraper.py` | pyppeteer | Parity engine. pyppeteer is effectively unmaintained and its own README points at Playwright. |
| `scraper_api_client.py` | 2Captcha Scraper API | One HTTP request, no local browser. **The richest path per row on a question URL** and useless on a topic one — see below. |

All three browser engines share `product_parser.py`, `page_flow.py`,
`output_writer.py`, `proxy_pool.py` and `captcha_solver.py`, so they agree on
rows, exit codes, run status and whether a run spends money. The offline suite
binds every shared-module call in every engine against the callee's real
signature, because two engines in a sibling repo once called one with a
keyword where the parameter was positional and both crashed on their first
fetch.

Known limits, stated rather than left to be discovered:

- **Selenium cannot use an authenticated remote CDP endpoint.** Playwright's
  `connect_over_cdp` and pyppeteer's `browserWSEndpoint` take a full
  `ws://user:pass@host:port` and authenticate on the WebSocket upgrade;
  chromedriver's `debuggerAddress` takes a bare `host:port` with nowhere to
  put a password.
- **Selenium cannot authenticate a proxy at all.** Credentials are stripped
  with a warning rather than silently half-working.
- `--fingerprint` and `--locale` exist on Playwright and Selenium and not on
  pyppeteer. The offline suite asserts that difference, so closing it needs a
  README edit rather than a quiet patch.

### Proxy traffic savers

A proxy is billed by traffic, so a run through `--proxy` / `--proxy-file` /
`QUORA_PROXY` does two things to avoid paying for bytes it does not use:

- **One pre-check before any browser starts.** A CONNECT through the proxy
  and a `HEAD /robots.txt` on the target host. Chromium reports a proxy's
  HTTP 407 as a navigation timeout, so a wrong or exhausted credential used
  to spend every retry before ending as `page_load_timeout`. Now a **407**
  (the gateway refused the credential, or the traffic balance is exhausted)
  or a **402** (proxy traffic/balance exhausted) ends the run in seconds with
  **exit 5** and `<out>.latest_attempt.meta.json` saying `status: failed`,
  `stop_reason: proxy_auth_failed` (or `proxy_balance_exhausted`). Any
  previous output and its `.meta.json` are left as they were. The message
  names the variable and never prints the credential. If the proxy does not
  answer at all, the run goes on as before and the browser makes its own
  attempt. No pre-check runs without a proxy or with `--cdp-endpoint`.
- **Images, video/audio and web fonts are not downloaded** through a local
  proxy: all three engines abort those requests (Playwright by resource type,
  pyppeteer through CDP's Fetch domain, Selenium by file extension with CDP
  `Network.setBlockedURLs`). Nothing this scraper reads is in them. Measured
  2026-10-20 on one question page, with no proxy and blocking forced on:
  262 rows either way, the same 30 fields, and the same non-null count in
  every field. `--load-media` (or `QUORA_LOAD_MEDIA=1`) loads them. Without a
  proxy, or over `--cdp-endpoint`, nothing is blocked.
- **Every run is metered and capped.** `--proxy-budget-mb` (default **10**,
  `0` = no cap, also `QUORA_PROXY_BUDGET_MB`). Once more than that has gone
  through the proxy, further requests are refused, the run stops before its
  next navigation or scroll, keeps the rows it has and exits **6** (or **5**
  with no rows), `stop_reason: proxy_budget_exceeded`. It never carries on
  past the cap. The sidecars (`<out>.meta.json`, and
  `<out>.latest_attempt.meta.json`, which every metered run writes) carry
  `proxy_bytes`, `proxy_budget_bytes` (`null` with no cap) and
  `proxy_budget_exceeded`, and the log ends with
  `Proxy traffic: X.X MB of Y MB budget`.

How the bytes are counted, per engine: Playwright sums `request.sizes()`
(request headers + body, response headers + body) of every finished or
failed request; pyppeteer reads CDP `Network.loadingFinished.encodedDataLength`
(bytes received, headers included) plus each request's line, headers and
body from `Network.requestWillBeSent`; Selenium reads the same CDP events
from chromedriver's performance log after each page and scroll. Only `http(s)` requests and responses that came over the network are counted: Chrome's own `chrome://`, `data:` and `blob:` loads, cache hits and Chrome's error page count nothing. The figure
is an **estimate of the payload through the tunnel**: TLS, the CONNECT
exchange and connections the browser opens for itself are not visible to any
of the engines, and add a few percent. Measured 2026-10-21 against a local
stub proxy that counted every byte it carried (a 60 kB page, a 30 kB
stylesheet, a 90 kB script): Playwright within 0.2%, pyppeteer 0.6%,
Selenium 0.7%. A megabyte here is 10^6 bytes. Nothing is metered without a
proxy or over `--cdp-endpoint`.

---

## The four paths, measured against each other

All four read the same rows into the same columns. What differs is how many
rows and how much of each, and on this site the difference is larger than
usual — measured 2026-09-15 on the same question URL:

| path | rows | payload-backed | cost |
|---|---|---|---|
| a browser engine, 1 scroll batch | 260 | 6 | free |
| Scraper API, one request | 6 | **6 of 6** | $0.0005 |

The API returns the SERVED response, so every row it produces comes out of
Quora's inlined payload with its upvote count, view count, creation time,
numeric ids and full text. A browser engine reaches forty times as many rows
and reads almost all of them off cards, which carry none of those columns.

On a TOPIC url the API returns **nothing at all** — 99,833 bytes, 3 inline
payloads, 0 answer objects, 0 cards — because a topic's answers arrive over a
later XHR. `--wait-element 'a.answer_timestamp'` does not help: the same URL
took sixteen seconds instead of three and came back with the same shell.

So: the API for a question read in depth-of-columns, a browser engine for
breadth of rows. A topic feed needs a browser engine, and since 2026-11-23 no
path has been verified to get one past the challenge (see
[Requirements and access](#requirements-and-access)).

## Do you need any of the paid products?

**Not to get started.** Playwright's own bundled Chromium, from an ordinary
DATACENTRE address, with no key and no proxy, was served HTTP 200 and the
full feed on **eight of the first fourteen** fetches on 2026-09-15, and the
six refusals cleared on the next attempt. That is a stronger result than it
sounds: a datacentre range is the first thing any bot manager scores, and
this one was served anyway.

**To keep going, yes.** Everything after the first fourteen fetches from that
same address was challenged — about thirty attempts over three hours, a
45-minute rest included, and a second language host made no difference.
Nothing about the address changed except how much it had been fetching.

Both statements are about the same route — an ordinary page fetch of a
question, topic or profile — and neither is a property of the site: what
decides it is the address and how much it has fetched lately. A fresh
address is not guaranteed a pass either. On 2026-11-05 a different
datacentre address, not used against Quora that day, was challenged on all
three fetches of one question page (exit 3), while the canary through a US
residential proxy exit was served the question and a topic feed in full the
same hour.

Topic feeds are the exception since 2026-11-23: refused from a datacentre
address and through a residential proxy alike (see
[Requirements and access](#requirements-and-access)), so for them no paid
product listed below is verified to help.

So what the paid products buy here, for question pages and profiles, is **rate**: many addresses is how you
fetch a lot of Quora, and one address plus a generous `--delay` is how you
fetch a little of it for free.

| product | what it buys here |
|---|---|
| [Proxies](https://2captcha.com/proxy) | spreads the request rate across addresses, which is the real limit |
| [Scraping Browser API](https://2captcha.com) | a remote browser over CDP, with persistent profiles — no browser infrastructure of your own |
| [Fingerprints](https://2captcha.com) | a consistent device identity across runs |
| [Scraper API](https://2captcha.com) | a question's answers in one request, with every column populated, for $0.0005 — measured. Not a topic feed: see the table below. |
| [Captcha solving](https://2captcha.com) | **nothing in this repo today, because this repo does not implement the Turnstile interception that Quora's refusal needs.** The refusal is a *managed* Cloudflare challenge whose sitekey is not in the markup; its arguments can be captured from `turnstile.render()` and solved as `TurnstileTaskProxyless` (see the captcha section above), but the solver here is wired for reCAPTCHA only. At most one solve is bought per page. |

All four sit behind one key. Put it in `.env` (see `.env.example`) rather than
on a command line — a secret in `argv` is readable by anything that can run
`ps` and lands in shell history.

```bash
python3 env_config.py     # prints what was picked up, WITHOUT secrets
```

---

## What Quora publishes, and where this reads it from

No JSON-LD anywhere: **0** `application/ld+json` blocks on topic, question,
profile, answer-permalink and language pages alike. And no server-rendered
content: **0** occurrences of Quora's own `q-box` class in the raw response
body of six captures, against 385-1165 in the hydrated document.

What the server does send is its own query results:

```
window.ansFrontendGlobals.data.inlineQueryResults.results["<hash>"]
    .push("{\"data\":{…}}")
```

That is this site's structured data, and where it covers a row it is richer
than anything rendered. Where it does not, the rendered card is read through
Quora's own test and logging hooks — `a.answer_timestamp`,
`.puppeteer_test_question_title`, `.spacing_log_answer_content`,
`.spacing_log_answer_header` — which are semantic names rather than build
hashes and were stable across every capture and every language host.

Measured coverage on four captures, two languages:

| capture | rows | author | body | credential | payload-backed |
|---|---|---|---|---|---|
| topic (en) | 30 | 30 | 30 | 28 | 0 |
| topic (es) | 30 | 30 | 30 | 27 | 0 |
| question (en) | 13 | 13 | 13 | 10 | 5 |
| profile (en) | 18 | 18 | 18 | 14 | 3 |

---

## Verification

Two free live runs on 2026-12-11 and the 2026-12-07 canary, at `c4cac46`, plus the two canaries before it. The 2Captcha
Scraping Browser API was not measured in this pass, and no topic feed has been
served to any client tried since 2026-11-23.

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-12-11, `c4cac46` | Question URL, Playwright, `--pages 1` | `xvfb-run`, visible browser (the default), one datacentre address (Hetzner), no proxy, no `.env` | exit 0, status complete, 6 rows: the session was served 6 of the question's 255 answers, and the run warned that it was |
| 2026-12-11, `c4cac46` | Topic URL, Playwright, `--pages 1` | the same | Cloudflare challenge, exit 3 |
| 2026-12-11, `c4cac46` | Offline suite and repository checks | `python3 smoke_test.py`, `python3 .github/ci_checks.py --all`, core requirements only | passed |
| 2026-12-07, `c4cac46` | [Canary](https://github.com/2scraper/quora-scraper/actions/workflows/canary.yml), question `What-is-machine-learning-4` | a GitHub runner, through the `QUORA_PROXY` secret (a 2Captcha residential exit) | 263 rows, status complete; 2–3% of rows payload-backed |
| 2026-12-07, `c4cac46` | Canary, topic `Machine-Learning` | the same | Cloudflare challenge on all 3 attempts, exit 3, `stop_reason: blocked_cloudflare` |
| 2026-11-23, 2026-11-30 | Canary, topic | the same | the same refusal; the last fully green canary was 2026-11-16 |

---

## Testing

```bash
python3 smoke_test.py        # offline, no network, no engine library needed
pytest                       # the same checks, wrapped as one pytest test
```

The suite passes with **no engine installed at all** — every engine import is
guarded and the skip is reported, because "skipped, engine absent" reads
exactly like a real import error. CI's `engine-smoke` job installs each engine
in its own virtualenv and fails if any group reports a skip.

Fixtures are cut from real captures by `make_fixtures.py`, which proves each
one parses **identically** to its untrimmed original, column for column.
Author names, profile slugs, credentials, answer bodies and cited links are
replaced with placeholders first; question titles, ids, counts, timestamps and
Quora's own markup stay verbatim.

`canary.yml` runs two real runs weekly (Mondays) — a question URL for the inline-payload
path and a topic URL for the DOM-only one — and asserts that each behaves the
way this README says it does. A run that did not parse real rows (blocked,
never got its content, partial, or empty) turns the badge red rather than
green: from a shared GitHub runner Cloudflare's challenge does refuse some
days, which is why the canary runs through a `QUORA_PROXY` secret. That proxy
kept the question half green, but the topic half has been refused through it
on every run from 2026-11-23 to 2026-12-07, so the badge has been red since
(last fully green: 2026-11-16). See [Verification](#verification).

Both canary runs pass `--proxy-budget-mb 25`, above the scraper's own 10 MB
default, which is unchanged. Measured 2026-10-21 through `QUORA_PROXY`: a
question run (3 pages) reached the 10 MB cap with images, video/audio and
fonts already blocked, so a 10 MB canary would stop on a healthy page. The
step summary shows each run's traffic against the budget recorded in its
sidecar, and a run that hits 25 MB still fails the job. A run that did not
complete has its `stop_reason` on that same line: exit 5 is both a refused
proxy login (`proxy_auth_failed`) and a parser that found nothing
(`parser_found_nothing`), and only the sidecar tells them apart.

The topic half asserts that `author_credential` is filled on at least one
row and never carries the author's name or the date, but not a share of
rows: a credential is optional on Quora, and the share follows whoever
posted to the topic that week (22 of 30 on 2026-11-05, every null a card
with no credential on it).

---

## Scope and licence

This scrapes **public pages**: topic feeds, question pages and profiles, as an
anonymous reader sees them. It does not log in, does not touch anything behind
Quora's sign-in wall, and `/search` is refused outright with that reason —
Quora answers an anonymous search request with the language home page rather
than with results.

Respect the site's terms and robots policy, and keep your request rate low —
the measurements above are as much about being a good citizen as about
getting data.

MIT. See [LICENSE](LICENSE), [CONTRIBUTING.md](CONTRIBUTING.md),
[SECURITY.md](SECURITY.md) and [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## Guides

- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [Goodreads scraper](https://github.com/2scraper/goodreads-scraper) — Lists, author books, search, full book pages and every…
- [Hacker News scraper](https://github.com/2scraper/hackernews-scraper) — Story lists, whole comment trees and profiles from Hacker…
- [Medium scraper](https://github.com/2scraper/medium-scraper) — Tag feeds, day archives, author pages and full story text…
- [Perplexity scraper](https://github.com/2scraper/perplexity-scraper) — Pages and Discover articles
- [Snapchat scraper](https://github.com/2scraper/snapchat-scraper) — Public Snapchat profiles, Spotlight engagement and story…
- [TikTok Ads scraper](https://github.com/2scraper/tiktok-ads-scraper) — EU and EEA ads from the TikTok Ad Library

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)

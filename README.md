# How to Scrape Shine.com: India Job Postings with Salaries in Rupees, Experience, Skills and Full Descriptions (Shine.com API)

> **Run it now, no code: [shine-jobs-scraper on the Apify Store](https://apify.com/bibian/shine-jobs-scraper)** &nbsp;|&nbsp; $0.002 per job posting ($2.00 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Shine.com scraper: India job postings with salary in lakh per year, experience, skills, location, industry and dates, as JSON, CSV or Excel, with no login. [Shine.com](https://www.shine.com) is one of India's large job portals, with 191,453 live postings on 22 November 2026. The site shows them as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with employer, cities, the experience asked in years, the pay as numbers in rupees a year when the employer shows it (a "8 - 16 Lakh/Yr" label becomes 800,000 and 1,600,000), the skills, the industry and functional areas, the posting date and the full description in plain text. It uses a free-to-try Apify Actor, from the console or from code, with no login and nothing to configure.

Searches this page answers: Shine.com scraper, shine.com jobs scraper, Shine API, India job postings dataset, India salaries by role, python developer jobs India data, how to scrape Shine.com, job postings in Bangalore, Pune and Hyderabad, salary in lakh per year, monitor new India jobs daily.

## What you get from the Shine.com scraper

- **Search like on the site, or take everything.** With nothing typed in, the run reads the whole board. Add keywords, one or several cities, a job type (contract, internship, work from home), a posting window, your years of experience, a minimum salary, or paste a Shine search page with its filters.
- **Salary as numbers.** `salaryMin` and `salaryMax` are rupees a year (`INR`, `year`), read from the exact figures of the posting page or from the "Lakh/Yr" label of the list. 16 of the 50 postings of the sample run carried one; the others are `null`, because the employer hides it.
- **Experience as numbers too.** `3 to 7 Yrs` is also `experienceYearsMin: 3` and `experienceYearsMax: 7`, and `experienceYears` filters on it.
- **Fresh means fresh.** `sortBy: date`, `postedWithin` and `onlyNew` work together: the Actor stops reading as soon as the postings are older than your window or already delivered.
- **Past the 200-posting limit.** A Shine search shows its first 200 postings only; with a larger `maxItems` the Actor reads the same search again with the site's own experience and pay bands and merges the results without duplicates.
- **A daily watch that charges only for what is new.** Tick `onlyNew` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered.
- **No personal data.** Recruiter names, phone numbers and e-mail addresses are removed from descriptions, titles and employer names; an employer named like a private person is left out.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 27 November 2026, 06:49 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the Shine fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`shine.com:<posting number>`), the posting number, and `shine.com`; the same from one run to the next |
| `url`, `title` | The posting page on Shine (the link to cite) and the title as published |
| `companyName`, `confidentialCompany`, `companyUrl` | The employer as Shine shows it, `null` with `true` when it is hidden or named like a private person, and `null` (Shine has no public employer page) |
| `locationLabel`, `city`, `region`, `postalCode`, `country` | The cities as the site lists them, the city (only when the posting lists exactly one), the state (with descriptions on), `null` (Shine has no postal codes), and `IN` (or the country when every place listed is abroad) |
| `remote` | `remote`, `hybrid`, `onsite` or `unknown`: only what the page flags or the title or text says in so many words (silence never counts as onsite) |
| `employmentType` | `full_time`, `part_time`, `contract`, `temporary`, `internship`, `apprenticeship`, `freelance` or `unknown`; read from the posting page, so `unknown` with descriptions off |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | The published pay as numbers, `INR` and `year`; all `null` when the employer hides it |
| `datePosted`, `validThrough` | Posting date (ISO 8601, Indian time `+05:30`) and the expiry date of the posting page (with descriptions on) |
| `experienceLevel`, `industry`, `skills` | The experience label of the site (`3 to 7 Yrs`), the industry of the posting (with descriptions on), and the skills the site lists |
| `locations`, `experienceYearsMin`, `experienceYearsMax` | Every city listed, and the experience range as numbers (`experienceYearsMax` is `null` for an open range such as `17 to >25 Yrs`) |
| `salaryLabel`, `functionalAreas`, `badges`, `isWalkIn` | The salary label as Shine writes it (`8 - 16 Lakh/Yr`), the functional areas (with descriptions on), the site's badges (`activelyHiring`, `earlyApplicant`, `walkIn`), and whether it is a walk-in drive |
| `applyUrl`, `companyId`, `searchUrl`, `scrapedAt` | The Shine page where the Apply button is (applying on Shine needs a candidate account), the employer's id on Shine, the Shine page the posting came from when the run started from one, and the extraction time |
| `description` | The posting as plain text, personal contact data removed; with `includeDescriptions` on (default) |

Five real rows from the sample run (the pre-filled search, a Python developer search ranked by relevance, so the dates are not all fresh):

| Title | Employer | Place | Experience | Pay (INR / year) | Posted |
|---|---|---|---|---|---|
| Senior Python Developer | Stalwart Management Consulting | Bangalore | 5 to 9 Yrs | 1,400,000-1,800,000 | 2026-11-11 |
| Python Developer - Mid Level | White Blink | Bangalore | 2 to 6 Yrs | - | 2026-11-26 |
| Python Backend Developer - Django, Postgresql | HR SEARCH INDIA PRIVATE LIMITED | Hyderabad | 3 to 8 Yrs | 800,000-1,400,000 | 2026-11-26 |
| Python Developer - GCP, Google Cloud, React | Alphacom Systems and Solutions Pvt Ltd | 10 cities (Kalyan, Panvel, Kolkata, Chennai...) | 3 to 6 Yrs | 100,000-1,000,000 | 2026-11-25 |
| Junior Software Developer - Java, Python | MEEDEN LABS PRIVATE LIMITED | Bangalore | 0 to 2 Yrs | 300,000-500,000 | 2026-11-25 |

## Use cases

- **Benchmark pay in India.** The salary range of each posting as numbers, so a lakh-per-year label becomes something you can sort, average and chart. The employer shows a salary on about one posting in three.
- **Watch who is hiring.** Employers, cities, skills and industries day after day, with a stable `id` and the posting date on every row.
- **Track skills and experience demand.** The skills the site lists for each posting, the experience range in years and the functional areas.
- **Feed a job alert or an aggregator.** One record per posting with the Shine page as `url`, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Copy a page from the site.** Run a search on shine.com, copy the address bar into **Search URLs** and get exactly what the page lists, including the site's experience and pay bands.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of shine.com: `shine.com/job-search/data-analyst-jobs-in-bangalore`, with the site's own filters (`?fexp=2`, `?fsalary=5`, `?emp_type=2`, `?sort=1`). The page number in the address is ignored. A single posting, a company page, another site or the "similar jobs" pages are refused. |
| `keywords` | A job title or skill (`python developer`, `accountant`). Shine ranks postings by how well they match the words. |
| `location` | One or more cities separated by commas (`Bangalore, Pune`): one search each, merged without duplicates. Shine only boosts a city in its ranking, so the Actor keeps the postings that list the city. `Bengaluru`, `Gurgaon`, `New Delhi` and other usual spellings are understood. Empty means all of India. |
| `jobType` | `any`, `contract`, `internship` or `work_from_home` (the site's own categories). |
| `sortBy` | `relevance` (the site's ranking, the default) or `date` (newest first). A pasted address that carries its own sort keeps it. |
| `postedWithin` | `any`, `1` (24 hours), `3`, `7`, `15` or `30` days. It applies to every search, pasted addresses included. With newest first, reading stops as soon as the postings get older. |
| `experienceYears` | Keep the postings whose required range includes this many years: `3` keeps "2 to 5 Yrs" and "3 to 7 Yrs", not "4 to 8 Yrs". `0` keeps the postings open to freshers. |
| `minSalaryLpa` | Keep the postings whose published salary reaches this many lakh a year (1 lakh = 100,000 rupees). Postings with no published salary are left out. |
| `maxItems` | The run stops once this many postings are saved (default 50, at most 20,000). A single search shows at most 200 postings; above that the Actor reads it again in slices. |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | Open every posting page (one request per second) to add the full description, the industry, the functional areas, the contract type, the state, the expiry date and the exact salary (default on). Off, the list pages carry 20 postings each and the run is much faster, with the title, company, cities, experience, salary label, skills and date only. |

The text fields make a search of their own when you fill them in; they do not narrow a pasted address. `postedWithin`, `experienceYears` and `minSalaryLpa` narrow every search, pasted addresses included. Leave everything empty to read the whole board.

Ready-to-copy inputs. The searches below were run on the Apify cloud on 28 November 2026 (00:42 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included). The first two returned 10 postings (in 12 and 11 seconds, $0.0225 each at the free-plan price); the daily watch returned 6 (in 9 seconds, $0.0145), because only 6 postings of that search were less than 24 hours old, all posted that Friday between 12:15 and 17:51 Indian time.

Data analysts in Bangalore (4 of the 10 postings published a pay):

```json
{
  "keywords": "data analyst",
  "location": "Bangalore",
  "maxItems": 100
}
```

A wider export: Java developers in Pune and Hyderabad paying at least 10 lakh a year, newest first, listing fields only (no description, so it is fast; all 10 of the test run published a pay, and all 10 list Pune, the first city of the search):

```json
{
  "keywords": "java developer",
  "location": "Pune, Hyderabad",
  "minSalaryLpa": 10,
  "sortBy": "date",
  "includeDescriptions": false,
  "maxItems": 1000
}
```

A daily watch on Python developer postings, charged only for what is new (set it on a daily schedule; 300 is a safety cap):

```json
{
  "keywords": "python developer",
  "sortBy": "date",
  "postedWithin": "1",
  "onlyNew": true,
  "maxItems": 300
}
```

Exactly the postings of a Shine search page (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json): 50 postings, 55 seconds):

```json
{
  "searchUrls": ["https://www.shine.com/job-search/python-developer-jobs"],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/shine-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the page `shine.com/job-search/python-developer-jobs` and 50 postings; clear the search URL and the run reads the whole board.
2. Add keywords and a city, a job type, a minimum salary or a posting window, or paste a Shine search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Newest first** and **Posted within** set to the last 24 hours in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the shine-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~shine-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Data analyst postings in Bangalore. Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: 'data analyst',
    location: 'Bangalore',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        const pay = job.salaryMin
            ? `${job.salaryMin}-${job.salaryMax ?? '?'} ${job.salaryCurrency}/${job.salaryPeriod}`
            : 'pay not stated';
        console.log(`${job.title} | ${job.companyName ?? 'confidential'} | ${job.locationLabel} | ${job.experienceLevel} | ${pay} | ${job.datePosted?.slice(0, 10)}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the shine-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~shine-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Job titles hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Data analyst postings in Bangalore. Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "data analyst",
    "location": "Bangalore",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    if job.get("salaryMin"):
        pay = f"{job['salaryMin']}-{job.get('salaryMax') or '?'} {job['salaryCurrency']}/{job['salaryPeriod']}"
    else:
        pay = "pay not stated"
    posted = (job.get("datePosted") or "")[:10]
    print(f"{job['title']} | {job.get('companyName') or 'confidential'} | {job.get('locationLabel')} | {job.get('experienceLevel')} | {pay} | {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because some posting titles hold characters its default code page cannot print.

## Pricing

Pay per result: **$0.002 per job posting** ($2.00 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; paid Apify plans get lower ones (the Store page shows the lowest tier, from $1.60 per 1,000). A run that saves 100 postings costs about $0.20 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used 78 MB at most. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (28 November 2026); the [Store page](https://apify.com/bibian/shine-jobs-scraper) is the reference.

## Limits and honest notes

- **A search shows at most 200 postings** (10 pages of 20): that is a limit of the site. A large `maxItems` makes the Actor read the search again in slices, which works best for broad searches; a narrow search ends when its slices stop bringing new postings.
- **Speed.** The pre-filled run (50 postings with full descriptions) took 55 seconds on 27 November, one request per posting at one request per second. With `includeDescriptions` off the list pages carry 20 postings each: 10 Java postings took 11 seconds in the test above.
- **About two postings in three hide their salary.** 16 of the 50 postings of the pre-filled run carried one, 4 of the 10 Bangalore data analysts, 2 of the 6 new Python postings. That is the employer's choice, not a missing field. `minSalaryLpa` keeps only postings that publish one.
- **The city is a ranking boost on Shine, not a filter.** `python developer jobs in pune` also lists postings of other cities. The Actor keeps the postings that list your city, so a city search can return fewer postings than the site announces. A posting open to several cities lists them all: 12 of the 50 postings of the pre-filled run did, and one posting of the Bangalore test lists 17 places, foreign ones included.
- **Relevance order brings old postings.** The pre-filled search is ranked by relevance, and its 50 postings range from 20 September to 26 November 2026. Use `sortBy: date` with `postedWithin` to monitor a market, though the freshest postings of a broad search match the keywords loosely.
- **Some postings are listed without their page opened.** The site's robots.txt asks robots to stay out of the pages whose address starts with `/jobs/1` or `/jobs/9`. Those postings are still delivered from their list card (title, employer, cities, experience, skills, salary label and date), but with no description, industry or expiry date.
- **`employmentType`, `industry` and `region` come from the posting page**: they are filled with `includeDescriptions` on. Without it `employmentType` is `unknown` (the 10 Java postings above), except when the title says "intern", "part time", "freelance" or "contract" in so many words.
- **`companyId` is not a unique employer key.** Nine different employers share the id `769865` among the 50 postings of the pre-filled run (White Blink, in the sample, is one of them). Use `companyName` to tell employers apart.
- **The industry is the one Shine files the posting under**, which for agencies is often the agency's own: `Senior Python Developer` of a consulting agency is filed under `BPO / Call Center` in the sample. 23 of the 50 postings are `IT Services & Consulting`, 5 are `BPO / Call Center`.
- **The board has repeats and bulk postings.** Agencies post the same role several times, and "work from home" searches return many data-entry postings. The Actor delivers each posting once; it does not judge them.
- **Employers named like a private person are left out on a best-effort basis**: 4 of the 50 postings of the sample run have `companyName: null` (hidden employers included). The test recognises common Indian given names and surnames next to each other; a name it does not know can still come through, and a company named like a person without a word such as Pvt or Ltd can be left out.
- **Contact data is removed on a best-effort basis** from descriptions, titles and employer names. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Polite by design.** At most one request per second, `Retry-After` respected, and the pages the site's robots.txt asks robots to stay out of are not opened.
- This is an unofficial tool, not affiliated with Shine.com. Check the rules that apply to your use of the data, for example data protection law.

## FAQ

**Do I need an account, cookies or a proxy for Shine?**
No. The Actor reads publicly visible pages only. If the site ever blocks a page, the Actor climbs a proxy ladder by itself.

**Can I paste a search from the site?**
Yes: `shine.com/job-search/data-analyst-jobs-in-bangalore`, with the site's own filters in the address (`?fexp=2`, `?fsalary=5`, `?emp_type=2`, `?sort=1`). A single posting, a company page or another site is refused.

**How do I get only new postings every day?**
Set `sortBy` to `date`, `postedWithin` to `1`, tick `onlyNew` and schedule the Actor daily. Each run reads newest first and delivers, and charges, only what no earlier run of the same search already delivered.

**Why is `employmentType` `unknown`?**
Because `includeDescriptions` is off, and the title does not say it. The contract type is on the posting page.

**Why does a posting show `salaryMin` and no `salaryMax`?**
Shine sometimes leaves the upper bound out of the posting page; when the list label has the same lower bound, the Actor completes the upper bound from it. When it does not, only the lower bound is published.

**Can I get the recruiter's phone or e-mail?**
No. The Actor does not collect personal contact data, and removes it from descriptions.

**Does it cover other countries or other sites of the same group?**
No: only the shine.com job search pages.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Naukrigulf Scraper: Gulf Jobs and Salaries](https://apify.com/bibian/naukrigulf-jobs-scraper): job postings from the UAE, Saudi Arabia, Qatar, Kuwait, Oman and Bahrain.
- [Foundit Scraper: Singapore, Malaysia & HK Jobs](https://apify.com/bibian/foundit-jobs-scraper): the Foundit job board for Singapore, Malaysia and Hong Kong.
- [Remote Jobs Worldwide · 8 Boards, One Schema](https://apify.com/bibian/remote-jobs-worldwide-scraper): remote postings from eight boards in one run.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.

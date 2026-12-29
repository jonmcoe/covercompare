# covercompare

Daily newspaper front page viewer and delivery service. Fetches covers, combines them side-by-side, and delivers via Discord webhook or email. Live at https://covercompare.io.

## Running the bot

```bash
python post_today.py                           # default papers (newsday + nypost)
python post_today.py 2025-11-15                # specific date
python post_today.py --config new_york         # all 3 NY papers left-to-right
python post_today.py --papers nypost dailynews # explicit paper list
```

## Flashback posts

Re-posts a previously generated image from `generated_images/`:

```bash
python flashback.py 2023-04-01
```

## Environment variables

- `COVERCOMPARE_DISCORD_WEBHOOK` — Discord webhook URL (required for `post_today.py` / `flashback.py`)
- `SMTP_HOST` — SMTP server (e.g. `smtp-relay.brevo.com`)
- `SMTP_PORT` — SMTP port, defaults to `587`
- `SMTP_USER` — SMTP login
- `SMTP_PASSWORD` — SMTP password / API key
- `SMTP_FROM_EMAIL` — verified sender address (e.g. `deliveries@covercompare.io`)
- `SMTP_FROM_NAME` — sender display name, defaults to `CoverCompare`
- `SMTP_REPLY_TO` — optional Reply-To address
- `COVERCOMPARE_BASE_URL` — base URL for unsubscribe links (e.g. `https://covercompare.io`)

## Paper sources

- **NY Post** (`nypost`): scrapes `nypost.com/cover/{date}/` to find the actual `P1_*.jpg` CDN filename (suffix varies day-to-day, e.g. `_LCF`, `_SX`); frontpages fallback
- **Newsday** (`newsday`): CloudFront CDN at `d2dr22b2lm4tvw.cloudfront.net/ny_nd/...`; has extra whitespace, trimmed automatically
- **NY Daily News** (`dailynews`): scraped from `frontpages.com/daily-news/` via base64-obfuscated script tag

## papers.yaml

Defines paper sources and named run configs. The `new_york` config runs all three papers ordered left-to-right by political lean.

Each paper has a `sources` list tried in order — first success wins, error only if all fail. This supports silent fallback between sources for papers available in multiple places.

## Paper formats

Papers have a `format` field in `papers.yaml`: `tabloid` (NY Post, Daily News, Newsday — roughly square-ish aspect ratio) or `broadsheet` (NYT, WSJ, WaPo, Globe etc — tall and narrow). Mixing formats in a single run works but looks awkward: broadsheets will dominate height and tabloids will appear wide and stubby by comparison. The `new_york` config is all-tabloid; most national paper combos are all-broadsheet.

The `format` field is metadata only — `combine.py` doesn't use it. A future enhancement could warn or auto-group by format.

## Adding a new paper

To add a paper, only `papers.yaml` needs to change (no Python edits needed for `frontpages` or `freedomforum` sources). Add an entry with a `sources` list:

```yaml
my-paper:
  name: "My Paper"
  sources:
    - source: frontpages
      slug: my-paper-slug
    - source: freedomforum
      code: ST_CODE
```

**`frontpages` source** — 1200px wide WebP, ~33 US dailies, scraped via base64-obfuscated inline script
- Browse index: https://www.frontpages.com/ — click any paper, the URL slug is the path component e.g. `the-new-york-times`
- Note: og:image/JSON-LD on these pages contains a *truncated* slug that 404s; the real one is only in the script tag
- Updates ~01:00–06:00 ET for major papers; `dateModified` in JSON-LD is in CET (shifts to CEST after late March European DST)
- Newsday edge case: frontpages labels Newsday's edition with the *next* calendar day
- The decoded `atob()` value has changed shape before: originally a site-relative path, as of Dec 2026 an absolute URL on `img.giornalone.it` (fetch uses `urljoin` to handle both). Since most papers' primary source is frontpages, a scheme change breaks many papers at once — papers with no fallback (USA Today, Daily News) fail outright
- `img.giornalone.it` hotlink-protects (since ~late Dec 2026): requests without a frontpages `Referer` get a 200 with a generic "immagine su www.giornalone.it" banner. `_fetch_frontpages` sends the page URL as Referer; `_PLACEHOLDER_MD5S` in fetch.py rejects the banner so fallbacks fire. If the banner changes, add its MD5 there and purge cached copies from `downloads/`

**`freedomforum` source** — 700px wide JPEG, ~19+ US dailies confirmed, direct CDN URL (no scraping)
- Browse index: https://www.freedomforum.org/todaysfrontpages/?tfp_display=gallery&tfp_region=USA&tfp_sort_by=state&tfp_state_letter=N (note: the website rate-limits bots but the CDN at `cdn.freedomforum.org` does not)
- Code format is `STATE_ABBREV` e.g. `MA_BG`, `DC_WP`, `NY_NYT`; day-of-month in URL is **not zero-padded** (`jpg5` not `jpg05`)
- NY Post and NY Daily News are not on freedomforum; use frontpages for those
- **Weekend staleness risk**: some papers (Miami Herald, Star Tribune, Arizona Republic) have been observed returning the previous day's image on weekends with a 200 response — no error raised, just silently stale content
- **Known working codes** (swept 2026-02-22, 46 found from 2360 probes — freshness as of that Sunday):

  | Code | Paper | Fresh? |
  |---|---|---|
  | NY_NYT | NY Times | ✓ |
  | NY_ND | Newsday | ✓ |
  | DC_WP | Washington Post | ✓ |
  | MA_BG | Boston Globe | ✓ |
  | CA_LAT | LA Times | ✓ |
  | CA_SFC | SF Chronicle | ✓ |
  | CA_MN | Mercury News | ✓ |
  | CA_DN | Daily News (CA) | ✓ |
  | TX_DMN | Dallas Morning News | ✓ |
  | TX_HC | Houston Chronicle | ✓ |
  | IL_CST | Chicago Sun-Times | ✓ |
  | IL_JG | Joliet Herald-News | ✓ |
  | PA_PI | Pittsburgh Post-Gazette | ✓ |
  | OH_TB | Toledo Blade | ✓ |
  | OH_DDN | Dayton Daily News | ✓ |
  | GA_AJC | Atlanta Journal-Constitution | ✓ |
  | WA_ST | Seattle Times | ✓ |
  | CO_DH | Denver Post | ✓ |
  | NJ_SL | Star-Ledger (NJ) | ✓ |
  | MN_PP | Pioneer Press | ✓ |
  | VA_DP | Daily Progress | ✓ |
  | NE_CT | Omaha World-Herald | ✓ |
  | SC_MN | The State (SC) | ✓ |
  | FL_MH | Miami Herald | stale weekends |
  | MI_DFP | Detroit Free Press | stale weekends |
  | MN_ST | Star Tribune | stale weekends |
  | OR_RG | Oregonian | stale weekends |
  | MA_ST | Springfield Republican | stale weekends |
  | NV_SUN | Las Vegas Sun | stale weekends |
  | TX_ST | San Antonio Express | frequently stale |
  | IL_JS | Journal Star (IL) | frequently stale |
  | IL_PDT | Peoria Journal Star | frequently stale |
  | OH_CD | Columbus Dispatch | frequently stale |
  | MI_HS | Holland Sentinel | frequently stale |
  | GA_AC | Augusta Chronicle | frequently stale |
  | AZ_AR | Arizona Republic | frequently stale |
  | WA_SUN | Spokesman-Review | frequently stale |
  | IN_PI | Indianapolis Star | frequently stale |
  | IN_JC | Journal & Courier (IN) | frequently stale |
  | IN_IS | Indiana State Journal | frequently stale |
  | IN_SP | South Bend Tribune | frequently stale |
  | KY_CJ | Courier-Journal (KY) | frequently stale |
  | KY_DN | Daily News (KY) | frequently stale |
  | TN_DH | Daily Herald (TN) | frequently stale |
  | TN_JS | Jackson Sun | frequently stale |
  | WI_SP | Wisconsin State Journal | frequently stale |

**`pagesuite` source** — 1200px wide JPEG, for papers whose e-edition runs on PageSuite (`edition.pagesuite-professional.co.uk`)
- URL pattern: `https://edition.pagesuite-professional.co.uk/get_image.aspx?w=1200&pbid={pbid}`
- `pbid` is a fixed UUID per publication — does not change day to day
- Always returns today's front page; **no historical date support**
- **How to find a pbid**: visit the paper's "Today's Paper" or replica page, open browser devtools, and look for the `PrintReplicaPromo` JS chunk or any `get_image.aspx?pbid=` reference. Alternatively, fetch the page HTML and search for `pbid=` or `pagesuite`. The UUID appears in the JS that renders the replica promo widget.
  - Seattle Times example: their `st-todays-paper` WP plugin JS contains `get_image.aspx?w=200&pbid=84d463e0-c035-4c49-902d-95c722bfe073`
- **Known pbids**:

  | Paper | pbid |
  |---|---|
  | Seattle Times | `84d463e0-c035-4c49-902d-95c722bfe073` |
  | Boston Globe | `2c60291d-c20c-4780-9829-b3d9a12687cf` |

**`kiosko` source** — 750px wide JPEG, good for papers not on frontpages/freedomforum (e.g. WSJ)
- Browse index: https://www.kiosko.net/us/ — URL slug is from `/us/np/{slug}.html`
- Date is scraped from the page rather than passed as a parameter — always reflects the most recent available issue, handling publication gaps (e.g. WSJ skips Sundays) automatically
- **Historical dates**: not supported — always fetches the latest available issue; saves under the actual paper date extracted from the page URL

**Historical date support by source** (relevant for flashback runs and `post_today.py YYYY-MM-DD`):

| Source | Historical dates? | Notes |
|---|---|---|
| `nypost_scrape` | Yes | Scrapes cover archive page by date |
| `newsday_cloudfront` | Yes | Full ISO date in CDN URL |
| `kiosko` | No — always latest | Scrapes page date; saves under actual paper date |
| `frontpages` | No — always latest | Scrapes live page; saves under actual paper date |
| `freedomforum` | No — today only | URL uses day-of-month only, no year/month |
| `pagesuite` | No — today only | Fixed pbid URL, always serves current edition |

**Choosing between sources for a paper on multiple**: prefer frontpages for resolution; prefer freedomforum for stability (no scraping). If frontpages changes its obfuscation scheme it will break all frontpages fetches at once.

## Directory conventions

Both directories are auto-created on first run and fully gitignored.

- `downloads/` — individual fetched covers, named `YYYY-MM-DD-papername.ext`
- `generated_images/` — combined output, named `YYYY-MM-DD-{label}.jpg`

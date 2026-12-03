# odiapedia-current-affairs

Daily Odisha and national current affairs for odiapedia.com/current-affairs, in English and Odia.
One file per day: days/YYYY-MM-DD.json. The Odiapedia backend reads this repository every 30 minutes.
Sources are always the original report or the official government release (PIB, CM's Office Odisha, ministries),
never education or coaching sites.

## Localities and popular places

`localities/list.json` is the list of every candidate place: city neighbourhoods, squares, markets, beaches,
waterfalls, hills, forts and other named places people search for. Each entry:

```json
{ "district": "puri", "slug": "swargadwara", "name": "Swargadwara", "nameOd": "ସ୍ୱର୍ଗଦ୍ୱାର", "kind": "Cremation ground",
  "town": "puri", "lat": 19.7945, "lon": 85.8178, "demand": 120, "status": "published",
  "note": "", "source": "osm", "sourceRef": "n123", "rev": "2026-12-01" }
```

- `district` is the district page slug (as in odiapedia.com/district/<slug>); `town` is the town page slug, if any.
- `status`: `candidate` (not looked at yet), `researching`, `published` (has an article), `thin` (looked, not enough
  real material for a page: say what is missing in `note`), `rejected` (not a real or separate place, a duplicate,
  or already covered elsewhere on the site: say why in `note`).
- `rev` must change whenever the article file changes; the site reads an article again only when its `rev` changes.

`localities/articles/<district>/<slug>.json` is the article for a `published` entry. It is published at
odiapedia.com/district/<district>/locality/<slug>, with a report-a-mistake button and photo and information
uploads that the team reviews. Rules:

- Only real material, from publicly available information. List the sources in `sources` when there are
  any; there is no minimum number of sources or sites, and a page needs none. Prefer official sources
  (district websites on odisha.gov.in, Odisha Tourism, Incredible India, ASI, the Odisha Review and Odisha Reference Annual on magazines.odisha.gov.in, government departments,
  Lok Sabha/Assembly records, gazetteers) and original news reports (OrissaPOST, Sambad English, OdishaBytes,
  OdishaTV, The Hindu, New Indian Express, Down To Earth, Mongabay, PTI), plus research papers. Search widely:
  there is usually much more than the first page of results.
- Wikipedia is not a source. Use it only to find leads, then cite the original it points to; a fact that only
  Wikipedia (or a Wikipedia mirror) states is left out. Never coaching or exam-prep sites, and avoid travel
  listicles and aggregators. Where sources disagree (a height, a date), say so.
- No invented details: no timings, prices, distances or "best time to visit" unless a source gives them.
- At least two sections and 1,200 characters of text; a place that does not have that much real material is
  marked `thin`, not padded.
- US English. Odia text keeps a space before the daṇḍa ( ।).
- Images: Wikimedia Commons only (`image.url` on upload.wikimedia.org, with `credit` and the Commons `page`).

The backend checks every article (backend/localities.go, `validateLocArticle`) and leaves a broken one off the site.

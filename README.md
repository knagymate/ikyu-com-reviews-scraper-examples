# Ikyu.com Reviews Scraper: Python & JavaScript examples

Download guest reviews of hotels and ryokans in Japan from Ikyu.com (一休.com) as JSON, CSV or Excel, with separate scores for service, facilities, bath, room, meals and satisfaction.

These examples use the [Ikyu.com Reviews Scraper](https://apify.com/knagymate/ikyu-com-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Ikyu.com.

## What you get

- Overall score and 6 sub-ratings per review on a 1 to 5 scale: service, facilities, bath or hot spring, room and amenities, satisfaction, meals
- Review title and full text as written, almost always in Japanese, and the hotel's reply
- Stay details: check-in date, booked room, number of rooms and guests
- Source of every review: written on Ikyu.com or on Yahoo! Travel Japan
- Sort by newest, recommended, highest or lowest rated, and stop at a cutoff date for scheduled runs

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Names, review IDs, titles, texts, photos, reply texts and stay details are left out, and dates are cut to the day.

## Who it is for

- **Hotels and ryokans in Japan:** see which sub-rating drags your score, next to the hotels around you
- **Travel companies:** check what Japanese guests say about a property before you offer it to your customers
- **Market researchers:** compare how Japanese travellers rate baths, meals and service in different regions
- **NLP and sentiment research:** Japanese review texts with up to seven scores as labels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrls": [
        {
            "url": "https://www.ikyu.com/00002577/"
        }
    ],
    "maxReviewsPerHotel": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/ikyu-com-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("reviewDate"), item.get("site"), item.get("ratings"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrls: [
    {
      url: "https://www.ikyu.com/00002577/"
    }
  ],
  maxReviewsPerHotel: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/ikyu-com-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.reviewDate, item.site, item.ratings);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.10 |
| 1,000 reviews | $5.00 | $2.00 |
| 10,000 reviews | $50.00 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/ikyu-com-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Read the newest reviews of a hotel | The 50 newest reviews of one beach resort in Okinawa, with all scores and the hotel's replies. | [latest-reviews.json](examples/latest-reviews.json) | [Run it](https://apify.com/knagymate/ikyu-com-reviews-scraper) |
| Monitor new reviews | Only reviews posted on or after the cutoff date, newest first. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/ikyu-com-reviews-scraper) |
| Find complaints | The 50 lowest rated reviews of a large hotel in Tokyo, so you read the problems without scrolling through the praise. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/ikyu-com-reviews-scraper) |
| Rate the bath and the meals of a ryokan | The recommended reviews of a hot spring ryokan in Hakone. Compare `ratings.bath` and `ratings.meal` with the overall score. | [ryokan-bath-and-meals.json](examples/ryokan-bath-and-meals.json) | [Run it](https://apify.com/knagymate/ikyu-com-reviews-scraper) |
| Only Yahoo! Travel Japan reviews | Ikyu.com also shows reviews from Yahoo! Travel Japan. This input returns only those; `IKYU` returns only Ikyu.com's own. | [yahoo-travel-reviews.json](examples/yahoo-travel-reviews.json) | [Run it](https://apify.com/knagymate/ikyu-com-reviews-scraper) |
| Compare two hotels | Two hotels next to Kyoto Station in one run, 25 newest reviews each. Group the results by `hotelSummary.hotelName`. | [compare-hotels.json](examples/compare-hotels.json) | [Run it](https://apify.com/knagymate/ikyu-com-reviews-scraper) |

## FAQ

**Which links work?** Hotel and ryokan pages on Ikyu.com with an 8-digit number, for example `https://www.ikyu.com/00000146/`. Links to the review tab, such as `https://www.ikyu.com/00000146/review/p2/`, work too and still start with the first review.

**How far back does it go?** In our tests in December 2026 the reviews went back two years. A hotel can have fewer reviews than the limit; then you get all of them.

**What are the limits?** `maxReviewsPerHotel` is the number of reviews per hotel; it is 100 by default. Several hotels can go into one run.

**How do I get only new reviews?** Set `cutoffDate` together with `sortBy: NEW`. The run stops at the first review older than that date, so other sort orders can miss newer reviews. If nothing is new, the dataset can be empty.

**Are the texts translated?** No, titles, texts and replies come as written, which is almost always Japanese. A sub-rating the guest did not give, often the meal, is empty.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Ikyu.com and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [JTB Japan Hotel Scraper](https://apify.com/knagymate/jtb-scraper): hotel, ryokan and package prices in Japan.
- [Trip.com & Ctrip Reviews Scraper](https://apify.com/knagymate/trip-com-reviews-scraper): hotel reviews with translated texts.
- [Agoda Reviews Scraper](https://apify.com/knagymate/fast-agoda-reviews-scraper): guest reviews of Agoda hotels.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.

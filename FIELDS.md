# Output fields of the Ikyu.com Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `recordType` | string | Type of record: individual guest review or hotel summary | `review` |
| `reviewId` | string | Ikyu internal review identifier | **personal** |
| `reviewDate` | string | Date and time when the review was posted (ISO 8601) | `2026-12-15 21:19:36+09:00` |
| `checkinDate` | string | Date of guest check-in / stay (YYYY-MM-DD) | **personal** |
| `reviewerName` | string | Reviewer handle or nickname | **personal** |
| `reviewTitle` | string | Title or headline of the review | **personal** |
| `reviewText` | string | Full text comment written by the guest | **personal** |
| `roomName` | string | Name or type of room booked | **personal** |
| `roomCount` | integer | Number of rooms booked | `1` |
| `usePeopleCount` | integer | Number of guests staying | **personal** |
| `site` | string | Original platform source of the review (IKYU or YAHOO_TRAVEL) | `IKYU` |
| `likes` | integer | Number of helpful/like votes for this review | `0` |
| `reply` | string | Hotel management response to the review if present | **personal** |
| `images` | array | Guest-uploaded photos attached to the review | **personal** |
| `images[].url` | string |  | **personal** |
| `images[].description` | string |  | **personal** |
| `images[].alt` | string |  | **personal** |
| `ratings` | object | Guest ratings on a 1-5 scale |  |
| `ratings.overall` | number | Overall rating score (1 to 5) | `4.33` |
| `ratings.customerService` | number | Customer service / staff rating (1 to 5) | `5` |
| `ratings.equipment` | number | Equipment / facility rating (1 to 5) | `4` |
| `ratings.bath` | number | Bathroom / hot spring rating (1 to 5) | `4` |
| `ratings.roomAmenity` | number | Room and amenities rating (1 to 5) | `5` |
| `ratings.satisfaction` | number | Overall satisfaction rating (1 to 5) | `5` |
| `ratings.meal` | number | Meal / dining rating (1 to 5) | `3` |
| `hotelSummary` | object | Aggregated hotel metadata and review metrics |  |
| `hotelSummary.hotelId` | string | 8-digit Ikyu accommodation ID | `00000146` |
| `hotelSummary.hotelName` | string | Official name of the property | `ホテルグランヴィア京都` |
| `hotelSummary.startUrl` | string | Original input URL provided to the Actor | `https://www.ikyu.com/00000146/` |
| `hotelSummary.actualUrl` | string | Final resolved URL after redirects | `https://www.ikyu.com/00000146/` |
| `hotelSummary.numberOfReviews` | integer | Total number of reviews available on Ikyu | `784` |
| `hotelSummary.ratings` | object |  |  |
| `hotelSummary.ratings.overall` | number | Aggregate average rating score on Ikyu | `4.54` |

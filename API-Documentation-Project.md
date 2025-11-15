Here’s the Markdown for the documentation that was saved to the example.

```
# The Met Collection API — Get Object by ID

Retrieve metadata for a specific object from The Metropolitan Museum of Art Collection API.

- Method: GET
- URL: https://collectionapi.metmuseum.org/public/collection/v1/objects/4

## Summary
Returns detailed information about an object, including title, artist, medium, dimensions, classification, culture, and images.

## Path and Query Parameters
- Path parameters: none
- Query parameters: none

## Headers
- None required

## Request Body
- None

## Example Response (200 OK)
```json
{
  "objectID": 4,
  "isHighlight": false,
  "accessionNumber": "1979.486.2",
  "accessionYear": "1979",
  "isPublicDomain": true,
  "primaryImage": "https://images.metmuseum.org/CRDImages/ad/original/DT1567.jpg",
  "primaryImageSmall": "https://images.metmuseum.org/CRDImages/ad/web-large/DT1567.jpg",
  "additionalImages": [],
  "constituents": [
    {
      "constituentID": 161110,
      "role": "Artist",
      "name": "Unidentified Artist",
      "constituentULAN_URL": "",
      "constituentWikidata_URL": ""
    }
  ],
  "department": "The American Wing",
  "objectName": "Sampler",
  "title": "Sampler",
  "culture": "American",
  "period": "",
  "dynasty": "",
  "reign": "",
  "portfolio": "",
  "artistRole": "",
  "artistPrefix": "",
  "artistDisplayName": "",
  "artistDisplayBio": "",
  "artistSuffix": "",
  "artistAlphaSort": "",
  "artistNationality": "",
  "artistBeginDate": "",
  "artistEndDate": "",
  "artistGender": "",
  "artistWikidata_URL": "",
  "artistULAN_URL": "",
  "objectDate": "1803",
  "objectBeginDate": 1803,
  "objectEndDate": 1803,
  "medium": "Silk on linen",
  "dimensions": "16 1/2 x 12 1/2 in. (41.9 x 31.8 cm)",
  "measurements": [
    {
      "elementName": "Overall",
      "elementDescription": null,
      "elementMeasurements": {
        "Height": 41.9,
        "Width": 31.8
      }
    }
  ],
  "creditLine": "Gift of Mrs. John M. Schiff, 1979",
  "geographyType": "",
  "city": "",
  "state": "",
  "county": "",
  "country": "",
  "region": "",
  "subregion": "",
  "locale": "",
  "locus": "",
  "excavation": "",
  "river": "",
  "classification": "Textiles-Embroidered",
  "rightsAndReproduction": "",
  "linkResource": "",
  "metadataDate": "2023-01-05T04:44:12.86Z",
  "repository": "Metropolitan Museum of Art, New York, NY",
  "objectURL": "https://www.metmuseum.org/art/collection/search/4",
  "tags": [],
  "objectWikidata_URL": "https://www.wikidata.org/wiki/Q19707084",
  "isTimelineWork": false,
  "GalleryNumber": "745"
}
```
(Note: This body was fetched live; fields may change over time. If you see differences, re-send the request to refresh.)

## Field Descriptions (selected)
- objectID: Integer unique identifier for the object.
- isHighlight: Boolean; true if the object is highlighted by the museum.
- accessionNumber: Museum’s accession identifier.
- accessionYear: Year of accession.
- isPublicDomain: Boolean; true if the image/metadata are public domain.
- primaryImage / primaryImageSmall: URLs to full-size and smaller images.
- additionalImages: Array of additional image URLs.
- constituents: Array of contributors (artists, makers) with roles and IDs.
- department: Department that holds the object.
- objectName: General name of the object (e.g., “Sampler”).
- title: Title of the work.
- culture: Cultural affiliation.
- objectDate: Human-readable date string.
- objectBeginDate / objectEndDate: Numeric year bounds.
- medium: Materials/technique used.
- dimensions: Human-readable dimensions.
- measurements: Structured dimensions data.
- creditLine: Credit or provenance note.
- classification: Broad classification (e.g., Textiles-Embroidered).
- metadataDate: Last update timestamp for metadata.
- repository: Holding institution.
- objectURL: Web page for the object on metmuseum.org.
- objectWikidata_URL: Wikidata entity URL, if available.
- GalleryNumber: Gallery where the object is exhibited (string).

## Status Codes
- 200 OK: Object found and returned.
- 404 Not Found: No object for the given ID.
- 429 Too Many Requests: Rate limit exceeded (rare, but possible).
- 5xx: Upstream server error.

## Usage Examples

### curl
```bash
curl -s https://collectionapi.metmuseum.org/public/collection/v1/objects/4
```

### JavaScript (fetch)
```js
const url = "https://collectionapi.metmuseum.org/public/collection/v1/objects/4";

fetch(url)
  .then(res => {
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json();
  })
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

## Notes
- Authentication: Not required.
- Rate limits: The Met API is public; heavy usage may be rate-limited—implement retries/backoff for robustness.
- CORS: Generally enabled for GET; suitable for client-side use.
- Data variability: Fields may be null or empty depending on the record; code defensively.
```

If you want, I can also:
- Add tests to the request to assert key fields and schema.
- Create a saved mock server from this example for front-end stubbing.
- Publish your collection’s documentation and generate a shareable URL.


# Missouri Contractor License Verification API

Verify whether a business is currently licensed as a contractor in Missouri, using data collected
directly from public government records rather than self-reported listings.

Missouri has no single statewide general contractor license — licensing is handled separately by
each city and county. That makes this data difficult to assemble, which is why broader national
contractor-license APIs typically skip Missouri entirely. This API covers five jurisdictions
directly: St. Louis City, St. Louis County, Kansas City, Springfield, and St. Charles County.

## What it does

- **Search by business name or license number**, scoped to any combination of the five
  jurisdictions above.
- **Track newly added licenses** on a polling schedule, for buyers who want to catch new activity
  rather than re-searching by name.
- **Search permit history and property ownership/assessment records by address** — a different
  question from license verification: who pulled a permit or owns a given property, not just
  whether a specific business is licensed.
- **OSHA safety-violation history and SAM.gov federal exclusion (debarment) checks**, as
  compliance risk-signal enrichments alongside license verification.
- **A coverage endpoint** for verifying real record counts and refresh freshness directly, rather
  than taking "5 jurisdictions, updated nightly" on faith.

Data is refreshed nightly directly from each jurisdiction's government source.

## Try it

The API is listed on RapidAPI:
[Missouri Contractor License Verification API](https://rapidapi.com/eureka-data-eureka-data-default/api/missouri-contractor-license-verification-api)

## API specification

[`openapi.yaml`](./openapi.yaml) in this repo is the full OpenAPI 3.0 spec — every endpoint,
parameter, and response shape, importable directly into Postman, Swagger UI, or any OpenAPI-aware
tool.

## Who this is for

Insurers, lenders, and property managers who need to verify a Missouri contractor's license before
underwriting, approving a loan, or hiring a vendor. Home-service marketplaces wanting a "verified
license" badge without building their own scraper. Compliance and risk teams doing vendor
onboarding who need an audit trail sourced from actual government records, not a contractor's own
word.

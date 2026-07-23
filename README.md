# NewsScanner automated data client

This public repository is the information and contact page for the automated
NewsScanner data client. It does not contain the NewsScanner application,
credentials, or collected market data.

## Client identity

- **Client:** NewsScanner
- **Operator:** NewsScanner project, operated through
  [@KingMeDong](https://github.com/KingMeDong)
- **Purpose:** Retrieve public market, economic, regulatory, and release-calendar
  information from official or otherwise approved sources; validate and
  normalize it; and present source-linked market information to NewsScanner
  users.
- **Contact:** Open a
  [provider or data-source request](https://github.com/KingMeDong/NewsScannerLive/issues/new/choose).

Automated requests identify the client with:

```text
NewsScanner/1.0 (+https://github.com/KingMeDong/NewsScannerLive)
```

## Responsible access

The NewsScanner client is intended to:

- access public endpoints only, unless a provider has separately authorized
  another access method;
- follow provider terms, documented request limits, and `Retry-After`
  instructions;
- use bounded concurrency, backoff, and caching to avoid unnecessary traffic;
- keep provider-specific protocols in isolated adapters while using a shared
  ingestion and quality pipeline;
- preserve exact source references and clearly distinguish source facts from
  normalized or derived results; and
- prevent user display or automated analysis when the applicable source rights
  have not been approved.

The client is not affiliated with, endorsed by, or acting on behalf of any data
provider.

## Provider-neutral design

This page identifies one NewsScanner client across all supported providers. It
is deliberately not tied to a particular country, market, statistics office,
central bank, or API.

Adding another reviewed dataset for an existing protocol should be a
configuration change. A genuinely different provider protocol may require a
new isolated adapter, but it must continue to feed the same ingestion,
provenance, rights, quality, and presentation pipeline.

## Provider and data-source requests

Providers and data owners can use the public issue tracker to report:

- request-rate or traffic concerns;
- attribution or licensing requirements;
- changed, deprecated, or retired endpoints;
- corrections to source metadata or normalized facts; and
- requests to pause or review automated access.

Please do not post credentials, private contact details, or other sensitive
information in a public issue.

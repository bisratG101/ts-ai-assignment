# Bug Explanation

## What was the bug?

`HttpClient.request()` sometimes sent requests **without** an OAuth2
`Authorization` header. This happened when callers passed `oauth2Token` as a
plain object (e.g. deserialized JSON) instead of an `OAuth2Token` instance.

## Why did it happen?

The refresh and header logic relied on `instanceof OAuth2Token`. A plain object
is truthy (so it didn’t count as “missing”) but fails the `instanceof` check, so
the client skipped the refresh path and also skipped the code that sets the
`Authorization` header.

## Why does your fix actually solve it?

The fix treats “not an `OAuth2Token` instance” as needing refresh (or
conversion) and also refreshes when an `OAuth2Token` is expired. That guarantees
the request has a **real, non-expired** `OAuth2Token` before sending, so the
`Authorization` header is added consistently.

## What’s one realistic case / edge case your tests still don’t cover?

An expiry boundary where `expiresAt === Math.floor(Date.now() / 1000)`. The
`expired` logic considers this expired (via `>=`), but there’s no test asserting
behavior exactly at that second (vs just before/after), so a future change could
silently alter that boundary.


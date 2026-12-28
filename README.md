<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="64"></a>
</p>
<h1 align="center">Crossly Kotlin SDK</h1>
<p align="center">Official Kotlin clients for the Crossly API: list once, sell across every marketplace, read orders, manage inventory and verify signed webhooks.</p>
<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/official-sdk.svg" alt="Official Crossly SDK" height="28"></a><br>
  <a href="https://central.sonatype.com/artifact/net.crossly/crossly-kotlin"><img src="https://img.shields.io/maven-central/v/net.crossly/crossly-kotlin" alt="Maven Central crossly-kotlin"></a>
  <a href="https://central.sonatype.com/artifact/net.crossly/crossly-kotlin-buyer"><img src="https://img.shields.io/maven-central/v/net.crossly/crossly-kotlin-buyer" alt="Maven Central crossly-kotlin-buyer"></a>
  <a href="https://github.com/crossly-dev/crossly-kotlin/actions/workflows/ci.yml"><img src="https://github.com/crossly-dev/crossly-kotlin/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/crossly-dev/crossly-kotlin/actions/workflows/release.yml"><img src="https://github.com/crossly-dev/crossly-kotlin/actions/workflows/release.yml/badge.svg" alt="Release"></a>
  <a href="https://github.com/crossly-dev/crossly-kotlin/blob/main/LICENSE"><img src="https://img.shields.io/github/license/crossly-dev/crossly-kotlin" alt="License"></a>
</p>
<p align="center">
  <a href="https://crossly.net/docs">Docs</a> ·
  <a href="https://crossly.net/docs/api-sdks">SDK guide</a> ·
  <a href="https://crossly.net/register">Free account</a> ·
  <a href="https://github.com/crossly-dev">All Crossly repos</a>
</p>

Generated from the public OpenAPI specs and released automatically when they change, with signed build provenance.

## Quick start

| client | for | install |
|---|---|---|
| seller | your store: listings, crossposting, orders, analytics | `net.crossly:crossly-kotlin` |
| buyer | shopping: cart, orders, wishlists, offers, cashback | `net.crossly:crossly-kotlin-buyer` |

Make a first call with the seller client (a Personal Access Token is in Crossly under Settings → API & developers → Personal access tokens; see
[Two clients, two credentials](#two-clients-two-credentials)):

```kotlin
// build.gradle.kts
implementation("net.crossly:crossly-kotlin:<latest release>")
```

```kotlin
import net.crossly.Crossly
import net.crossly.apis.ListingsApi

// Once, at start-up: the generated client builds its HTTP client on first use.
Crossly.configure(token = System.getenv("CROSSLY_TOKEN"))  // crossly_pat_…
val listings = ListingsApi()

// Every listing, page by page as the sequence is consumed.
// Optional parameters default to null: name the ones you set.
Crossly.paginate({ page, limit -> listings.listListings(page = page, limit = limit) }) { it.data }
    .forEach { println("${it.id} ${it.title} ${it.status}") }
```

`Crossly.configure` sets up the generated client (bearer token, `User-Agent: crossly-kotlin/<version>`,
timeouts) and adds what it lacks: a 429, a 5xx or a dropped connection is retried with exponential backoff that
honours `Retry-After`; every POST and PATCH carries an `Idempotency-Key`, so a retried write is applied once
(`Crossly.withIdempotencyKey(key) { … }` sets your own). `paginate` returns a lazy `Sequence`;
`net.crossly.client.paginateFlow` is the same as a `Flow` (bring kotlinx-coroutines). The buyer twin is
`net.crossly.buyer.CrosslyBuyer`.

List calls return `{ data, pagination }` and page with `page` and `limit`. Money fields named `…_cents` are
integer cents. Generated methods throw `ClientException` / `ServerException`; wrap a call in `Crossly.call { … }` (`paginate` does it for you) to get `net.crossly.client.CrosslyException` instead, with `status`, `code` (the API's `error.code`), `details`, `retryAfterSeconds` and `correlationId` for support.

## Two clients, two credentials

| client | credential |
|---|---|
| seller | a Personal Access Token (`crossly_pat_…`, Settings → API & developers → Personal access tokens) or a seller OAuth token |
| buyer | a buyer OAuth token (an Atlas access token) with `buyer:*` scopes; a seller token is refused |

They are not interchangeable: a seller token is refused by the buyer API and the reverse, even for the same
Crossly account. A 401 from a call that looks right usually means the other client's token.

## Webhooks

Crossly signs every webhook with `Crossly-Signature: t=<unix>,v1=<hex HMAC-SHA256 of "t.body">`. The verifier
ships in the seller and buyer packages and checks the signature in constant time, rejects a timestamp more than
five minutes old, and returns the parsed event:

```kotlin
import net.crossly.webhooks.CrosslyWebhooks

// rawBody: the exact bytes received, before any JSON parsing
val event: String = try {
    CrosslyWebhooks.verify(rawBody, signatureHeader, System.getenv("CROSSLY_WEBHOOK_SECRET"))
} catch (e: CrosslyWebhooks.VerificationException) {
    // e.reason: malformed_header | bad_signature | timestamp_out_of_tolerance | missing_secret -> answer 400
    return
}
```

Verify the raw bytes, not a re-serialised body. `webhooks/` holds the same verifier on its own, with the shared
test vectors every language's port is checked against on each build.

## Reference documentation

Every API class, method and parameter of both packages, with an example per call, is at
[crossly-kotlin.readthedocs.io](https://crossly-kotlin.readthedocs.io/). It is rebuilt from this repository on every release.
Guides and the HTTP API itself are in the [Crossly docs](https://crossly.net/docs).

## Webhooks in Ktor

Install the route-scoped plugin on your webhook route: it verifies the signature over the raw body before the
handler runs, answers 400 to anything that does not verify, and leaves the verified JSON in
`call.crosslyWebhookBody`.

```kotlin
import net.crossly.webhooks.ktor.CrosslyWebhookVerification
import net.crossly.webhooks.ktor.crosslyWebhookBody

routing {
    route("/webhooks/crossly") {
        install(CrosslyWebhookVerification) { secret = System.getenv("CROSSLY_WEBHOOK_SECRET") }
        post {
            val event = call.crosslyWebhookBody  // parse with your own serializer; answer fast
            call.respond(HttpStatusCode.NoContent)
        }
    }
}
```

Ktor 3 is compiled against, not depended on: your app brings its own. In Spring, take the body as
`@RequestBody body: ByteArray` and pass it to `CrosslyWebhooks.verify` (do not add the Java SDK as well: both
ship a `net.crossly.webhooks.CrosslyWebhooks`, with different shapes).
Runnable versions are in [examples/](examples).

## Where things are

| client | API classes | models | API reference pages |
|---|---|---|---|
| seller | `seller/src/main/kotlin/net/crossly/apis/` | `seller/src/main/kotlin/net/crossly/models/<area>/` | `seller/docs/` |
| buyer | `buyer/src/main/kotlin/net/crossly/buyer/apis/` | `buyer/src/main/kotlin/net/crossly/buyer/models/<area>/` | `buyer/docs/` |

One class per API group (`OrdersApi`, `ListingsApi`, …), one model per type, the
models grouped one folder per product area (`vault`, `world`, `order`, …). A type
several endpoints share is ONE model, named after where it first appears
(`GetOrderResponse`, `ListOrdersItem`) or, for small shared shapes such as `{ ok }`,
after its fields (`OkResponse`). Each client README lists every method.

## Versions and changelog

Semantic versioning. While the version is 0.x, a release that removes an operation or a model bumps the minor
version; anything else bumps the patch. Every [CHANGELOG](CHANGELOG.md) entry lists the operations and models
that were added, changed or removed in the specs it was generated from.

## Verifying a release

Every release artifact is built on GitHub-hosted runners by [release.yml](.github/workflows/release.yml) and
carries a signed SLSA provenance attestation:

```sh
gh attestation verify <downloaded-file> --repo crossly-dev/crossly-kotlin
```

## Contributing

`seller/`, `buyer/` and `webhooks/` are generated, so a pull request that edits them would be overwritten by the
next release. Open an issue instead: the fix goes into the API spec or the generator, and every language picks it
up. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to regenerate locally.

## Links

- [Crossly](https://crossly.net): list once, sell on eBay, Poshmark, Mercari, Depop, Etsy and more
- [Create a free Crossly account](https://crossly.net/register)
- SDK guide: https://crossly.net/docs/api-sdks · API reference and guides: https://crossly.net/docs
- Other languages and all Crossly developer tools: https://github.com/crossly-dev
- TypeScript (Node and browsers): [`@crossly/sdk`](https://github.com/crossly-dev/crossly-sdk); command line: [`@crossly/cli`](https://github.com/crossly-dev/crossly-cli); AI agents: [`@crossly/mcp`](https://github.com/crossly-dev/crossly-mcp)

## Help

Questions or bugs: [support@crossly.net](mailto:support@crossly.net), [crossly.net/contact](https://crossly.net/contact), or open an issue here.

## License

[MIT](LICENSE)

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>

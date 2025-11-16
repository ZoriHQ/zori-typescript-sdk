# zorihq

Developer-friendly & type-safe Typescript SDK specifically catered to leverage *zorihq* API.

[![Built by Speakeasy](https://img.shields.io/badge/Built_by-SPEAKEASY-374151?style=for-the-badge&labelColor=f3f4f6)](https://www.speakeasy.com/?utm_source=zorihq&utm_campaign=typescript)
[![License: MIT](https://img.shields.io/badge/LICENSE_//_MIT-3b5bdb?style=for-the-badge&labelColor=eff6ff)](https://opensource.org/licenses/MIT)


<br /><br />
> [!IMPORTANT]
> This SDK is not yet ready for production use. To complete setup please follow the steps outlined in your [workspace](https://app.speakeasy.com/org/zorihq/dev). Delete this section before > publishing to a package manager.

<!-- Start Summary [summary] -->
## Summary

For more information about the API: [Zori API Documentation](https://docs.zorihq.com)
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [zorihq](#zorihq)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!TIP]
> To finish publishing your SDK to npm and others you must [run your first generation action](https://www.speakeasy.com/docs/github-setup#step-by-step-guide).


The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add https://github.com/ZoriHQ/zori-typescript-sdk
```

### PNPM

```bash
pnpm add https://github.com/ZoriHQ/zori-typescript-sdk
```

### Bun

```bash
bun add https://github.com/ZoriHQ/zori-typescript-sdk
```

### Yarn

```bash
yarn add https://github.com/ZoriHQ/zori-typescript-sdk
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsEventsFilterOptions({
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name         | Type   | Scheme  | Environment Variable  |
| ------------ | ------ | ------- | --------------------- |
| `apiKeyAuth` | apiKey | API key | `ZORIHQ_API_KEY_AUTH` |

To authenticate with the API the `apiKeyAuth` parameter must be set when initializing the SDK client instance. For example:
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsEventsFilterOptions({
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [analytics](docs/sdks/analytics/README.md)

* [getApiV1AnalyticsEventsFilterOptions](docs/sdks/analytics/README.md#getapiv1analyticseventsfilteroptions) - Get event filter options
* [getApiV1AnalyticsEventsRecent](docs/sdks/analytics/README.md#getapiv1analyticseventsrecent) - Get recent events
* [getApiV1AnalyticsRetentionChurnRate](docs/sdks/analytics/README.md#getapiv1analyticsretentionchurnrate) - Get churn rate
* [getApiV1AnalyticsRetentionCohorts](docs/sdks/analytics/README.md#getapiv1analyticsretentioncohorts) - Get cohort analysis
* [getApiV1AnalyticsTilesBounceRate](docs/sdks/analytics/README.md#getapiv1analyticstilesbouncerate) - Get bounce rate tile
* [getApiV1AnalyticsTilesDau](docs/sdks/analytics/README.md#getapiv1analyticstilesdau) - Get daily active users tile
* [getApiV1AnalyticsTilesMau](docs/sdks/analytics/README.md#getapiv1analyticstilesmau) - Get monthly active users tile
* [getApiV1AnalyticsTilesPagesPerSession](docs/sdks/analytics/README.md#getapiv1analyticstilespagespersession) - Get pages per session tile
* [getApiV1AnalyticsTilesReturnRate](docs/sdks/analytics/README.md#getapiv1analyticstilesreturnrate) - Get return rate tile
* [getApiV1AnalyticsTilesSessionDuration](docs/sdks/analytics/README.md#getapiv1analyticstilessessionduration) - Get session duration tile
* [getApiV1AnalyticsTilesTimeBetweenVisits](docs/sdks/analytics/README.md#getapiv1analyticstilestimebetweenvisits) - Get time between visits tile
* [getApiV1AnalyticsTilesTrafficByCountry](docs/sdks/analytics/README.md#getapiv1analyticstilestrafficbycountry) - Get traffic by country
* [getApiV1AnalyticsTilesTrafficByReferer](docs/sdks/analytics/README.md#getapiv1analyticstilestrafficbyreferer) - Get traffic by referer
* [getApiV1AnalyticsTilesTrafficByUtm](docs/sdks/analytics/README.md#getapiv1analyticstilestrafficbyutm) - Get traffic by UTM parameters
* [getApiV1AnalyticsTilesUniqueSessions](docs/sdks/analytics/README.md#getapiv1analyticstilesuniquesessions) - Get unique sessions tile
* [getApiV1AnalyticsTilesUniqueVisitors](docs/sdks/analytics/README.md#getapiv1analyticstilesuniquevisitors) - Get unique visitors tile
* [getApiV1AnalyticsTilesWau](docs/sdks/analytics/README.md#getapiv1analyticstileswau) - Get weekly active users tile
* [getApiV1AnalyticsTimeline](docs/sdks/analytics/README.md#getapiv1analyticstimeline) - Get unique visitors timeline
* [getApiV1AnalyticsVisitorsDevice](docs/sdks/analytics/README.md#getapiv1analyticsvisitorsdevice) - Get visitors by device type
* [postApiV1AnalyticsVisitorsIdentify](docs/sdks/analytics/README.md#postapiv1analyticsvisitorsidentify) - Manually identify a visitor
* [getApiV1AnalyticsVisitorsProfile](docs/sdks/analytics/README.md#getapiv1analyticsvisitorsprofile) - Get visitor profile
* [getApiV1AnalyticsVisitorsTop](docs/sdks/analytics/README.md#getapiv1analyticsvisitorstop) - Get top visitors with payment data

### [authentication](docs/sdks/authentication/README.md)

* [postApiV1AuthLogin](docs/sdks/authentication/README.md#postapiv1authlogin) - Login to OSS deployment

### [paymentProviders](docs/sdks/paymentproviders/README.md)

* [getApiV1PaymentProviders](docs/sdks/paymentproviders/README.md#getapiv1paymentproviders) - List payment providers
* [postApiV1PaymentProviders](docs/sdks/paymentproviders/README.md#postapiv1paymentproviders) - Create a new payment provider
* [getApiV1PaymentProvidersInstructions](docs/sdks/paymentproviders/README.md#getapiv1paymentprovidersinstructions) - Get provider connection instructions
* [getApiV1PaymentProvidersStripeAppCallback](docs/sdks/paymentproviders/README.md#getapiv1paymentprovidersstripeappcallback) - Handle Stripe App OAuth callback
* [deleteApiV1PaymentProvidersId](docs/sdks/paymentproviders/README.md#deleteapiv1paymentprovidersid) - Delete a payment provider
* [getApiV1PaymentProvidersId](docs/sdks/paymentproviders/README.md#getapiv1paymentprovidersid) - Get a payment provider
* [putApiV1PaymentProvidersId](docs/sdks/paymentproviders/README.md#putapiv1paymentprovidersid) - Update a payment provider

### [projects](docs/sdks/projects/README.md)

* [postApiV1Projects](docs/sdks/projects/README.md#postapiv1projects) - Create a new project
* [getApiV1ProjectsList](docs/sdks/projects/README.md#getapiv1projectslist) - List organization projects
* [deleteApiV1ProjectsId](docs/sdks/projects/README.md#deleteapiv1projectsid) - Delete a project
* [getApiV1ProjectsId](docs/sdks/projects/README.md#getapiv1projectsid) - Get a project
* [putApiV1ProjectsId](docs/sdks/projects/README.md#putapiv1projectsid) - Update a project

### [revenue](docs/sdks/revenue/README.md)

* [getApiV1RevenueAttributionOrigin](docs/sdks/revenue/README.md#getapiv1revenueattributionorigin) - Get revenue attribution by traffic origin
* [getApiV1RevenueAttributionUtm](docs/sdks/revenue/README.md#getapiv1revenueattributionutm) - Get revenue attribution by UTM parameters
* [postApiV1RevenueCohortMetrics](docs/sdks/revenue/README.md#postapiv1revenuecohortmetrics) - Get cohort revenue metrics
* [getApiV1RevenueConversionMetrics](docs/sdks/revenue/README.md#getapiv1revenueconversionmetrics) - Get conversion metrics
* [getApiV1RevenueCustomersProfile](docs/sdks/revenue/README.md#getapiv1revenuecustomersprofile) - Get customer revenue profile
* [getApiV1RevenueCustomersTop](docs/sdks/revenue/README.md#getapiv1revenuecustomerstop) - Get top revenue customers
* [getApiV1RevenueDashboard](docs/sdks/revenue/README.md#getapiv1revenuedashboard) - Get revenue dashboard
* [getApiV1RevenueTimeline](docs/sdks/revenue/README.md#getapiv1revenuetimeline) - Get revenue timeline

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`analyticsGetApiV1AnalyticsEventsFilterOptions`](docs/sdks/analytics/README.md#getapiv1analyticseventsfilteroptions) - Get event filter options
- [`analyticsGetApiV1AnalyticsEventsRecent`](docs/sdks/analytics/README.md#getapiv1analyticseventsrecent) - Get recent events
- [`analyticsGetApiV1AnalyticsRetentionChurnRate`](docs/sdks/analytics/README.md#getapiv1analyticsretentionchurnrate) - Get churn rate
- [`analyticsGetApiV1AnalyticsRetentionCohorts`](docs/sdks/analytics/README.md#getapiv1analyticsretentioncohorts) - Get cohort analysis
- [`analyticsGetApiV1AnalyticsTilesBounceRate`](docs/sdks/analytics/README.md#getapiv1analyticstilesbouncerate) - Get bounce rate tile
- [`analyticsGetApiV1AnalyticsTilesDau`](docs/sdks/analytics/README.md#getapiv1analyticstilesdau) - Get daily active users tile
- [`analyticsGetApiV1AnalyticsTilesMau`](docs/sdks/analytics/README.md#getapiv1analyticstilesmau) - Get monthly active users tile
- [`analyticsGetApiV1AnalyticsTilesPagesPerSession`](docs/sdks/analytics/README.md#getapiv1analyticstilespagespersession) - Get pages per session tile
- [`analyticsGetApiV1AnalyticsTilesReturnRate`](docs/sdks/analytics/README.md#getapiv1analyticstilesreturnrate) - Get return rate tile
- [`analyticsGetApiV1AnalyticsTilesSessionDuration`](docs/sdks/analytics/README.md#getapiv1analyticstilessessionduration) - Get session duration tile
- [`analyticsGetApiV1AnalyticsTilesTimeBetweenVisits`](docs/sdks/analytics/README.md#getapiv1analyticstilestimebetweenvisits) - Get time between visits tile
- [`analyticsGetApiV1AnalyticsTilesTrafficByCountry`](docs/sdks/analytics/README.md#getapiv1analyticstilestrafficbycountry) - Get traffic by country
- [`analyticsGetApiV1AnalyticsTilesTrafficByReferer`](docs/sdks/analytics/README.md#getapiv1analyticstilestrafficbyreferer) - Get traffic by referer
- [`analyticsGetApiV1AnalyticsTilesTrafficByUtm`](docs/sdks/analytics/README.md#getapiv1analyticstilestrafficbyutm) - Get traffic by UTM parameters
- [`analyticsGetApiV1AnalyticsTilesUniqueSessions`](docs/sdks/analytics/README.md#getapiv1analyticstilesuniquesessions) - Get unique sessions tile
- [`analyticsGetApiV1AnalyticsTilesUniqueVisitors`](docs/sdks/analytics/README.md#getapiv1analyticstilesuniquevisitors) - Get unique visitors tile
- [`analyticsGetApiV1AnalyticsTilesWau`](docs/sdks/analytics/README.md#getapiv1analyticstileswau) - Get weekly active users tile
- [`analyticsGetApiV1AnalyticsTimeline`](docs/sdks/analytics/README.md#getapiv1analyticstimeline) - Get unique visitors timeline
- [`analyticsGetApiV1AnalyticsVisitorsDevice`](docs/sdks/analytics/README.md#getapiv1analyticsvisitorsdevice) - Get visitors by device type
- [`analyticsGetApiV1AnalyticsVisitorsProfile`](docs/sdks/analytics/README.md#getapiv1analyticsvisitorsprofile) - Get visitor profile
- [`analyticsGetApiV1AnalyticsVisitorsTop`](docs/sdks/analytics/README.md#getapiv1analyticsvisitorstop) - Get top visitors with payment data
- [`analyticsPostApiV1AnalyticsVisitorsIdentify`](docs/sdks/analytics/README.md#postapiv1analyticsvisitorsidentify) - Manually identify a visitor
- [`authenticationPostApiV1AuthLogin`](docs/sdks/authentication/README.md#postapiv1authlogin) - Login to OSS deployment
- [`paymentProvidersDeleteApiV1PaymentProvidersId`](docs/sdks/paymentproviders/README.md#deleteapiv1paymentprovidersid) - Delete a payment provider
- [`paymentProvidersGetApiV1PaymentProviders`](docs/sdks/paymentproviders/README.md#getapiv1paymentproviders) - List payment providers
- [`paymentProvidersGetApiV1PaymentProvidersId`](docs/sdks/paymentproviders/README.md#getapiv1paymentprovidersid) - Get a payment provider
- [`paymentProvidersGetApiV1PaymentProvidersInstructions`](docs/sdks/paymentproviders/README.md#getapiv1paymentprovidersinstructions) - Get provider connection instructions
- [`paymentProvidersGetApiV1PaymentProvidersStripeAppCallback`](docs/sdks/paymentproviders/README.md#getapiv1paymentprovidersstripeappcallback) - Handle Stripe App OAuth callback
- [`paymentProvidersPostApiV1PaymentProviders`](docs/sdks/paymentproviders/README.md#postapiv1paymentproviders) - Create a new payment provider
- [`paymentProvidersPutApiV1PaymentProvidersId`](docs/sdks/paymentproviders/README.md#putapiv1paymentprovidersid) - Update a payment provider
- [`projectsDeleteApiV1ProjectsId`](docs/sdks/projects/README.md#deleteapiv1projectsid) - Delete a project
- [`projectsGetApiV1ProjectsId`](docs/sdks/projects/README.md#getapiv1projectsid) - Get a project
- [`projectsGetApiV1ProjectsList`](docs/sdks/projects/README.md#getapiv1projectslist) - List organization projects
- [`projectsPostApiV1Projects`](docs/sdks/projects/README.md#postapiv1projects) - Create a new project
- [`projectsPutApiV1ProjectsId`](docs/sdks/projects/README.md#putapiv1projectsid) - Update a project
- [`revenueGetApiV1RevenueAttributionOrigin`](docs/sdks/revenue/README.md#getapiv1revenueattributionorigin) - Get revenue attribution by traffic origin
- [`revenueGetApiV1RevenueAttributionUtm`](docs/sdks/revenue/README.md#getapiv1revenueattributionutm) - Get revenue attribution by UTM parameters
- [`revenueGetApiV1RevenueConversionMetrics`](docs/sdks/revenue/README.md#getapiv1revenueconversionmetrics) - Get conversion metrics
- [`revenueGetApiV1RevenueCustomersProfile`](docs/sdks/revenue/README.md#getapiv1revenuecustomersprofile) - Get customer revenue profile
- [`revenueGetApiV1RevenueCustomersTop`](docs/sdks/revenue/README.md#getapiv1revenuecustomerstop) - Get top revenue customers
- [`revenueGetApiV1RevenueDashboard`](docs/sdks/revenue/README.md#getapiv1revenuedashboard) - Get revenue dashboard
- [`revenueGetApiV1RevenueTimeline`](docs/sdks/revenue/README.md#getapiv1revenuetimeline) - Get revenue timeline
- [`revenuePostApiV1RevenueCohortMetrics`](docs/sdks/revenue/README.md#postapiv1revenuecohortmetrics) - Get cohort revenue metrics

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsEventsFilterOptions({
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  }, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsEventsFilterOptions({
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`ZoriHqError`](./src/models/errors/zorihqerror.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                            |
| ------------------- | ---------- | ------------------------------------------------------ |
| `error.message`     | `string`   | Error message                                          |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                     |
| `error.headers`     | `Headers`  | HTTP response headers                                  |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned. |
| `error.rawResponse` | `Response` | Raw HTTP response                                      |

### Example
```typescript
import { ZoriHq } from "zorihq";
import * as errors from "zorihq/models/errors";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  try {
    const result = await zoriHq.analytics.getApiV1AnalyticsEventsFilterOptions({
      customerId: "cus_xyz789",
      projectId: "proj_123",
      referrer: "https://google.com",
      utmtag: "utm_source",
      utmtagValue: "google",
      visitorId: "visitor_abc123",
    });

    console.log(result);
  } catch (error) {
    if (error instanceof errors.ZoriHqError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);
    }
  }
}

run();

```

### Error Classes
**Primary error:**
* [`ZoriHqError`](./src/models/errors/zorihqerror.ts): The base class for HTTP error responses.

<details><summary>Less common errors (6)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/httpclienterrors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/httpclienterrors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/httpclienterrors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/httpclienterrors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/httpclienterrors.ts): Unrecognised or unexpected error.


**Inherit from [`ZoriHqError`](./src/models/errors/zorihqerror.ts)**:
* [`ResponseValidationError`](./src/models/errors/responsevalidationerror.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>
<!-- End Error Handling [errors] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to use the `"beforeRequest"` hook to to add a
custom header and a timeout to requests and how to use the `"requestError"` hook
to log errors:

```typescript
import { ZoriHq } from "zorihq";
import { HTTPClient } from "zorihq/lib/http";

const httpClient = new HTTPClient({
  // fetcher takes a function that has the same signature as native `fetch`.
  fetcher: (request) => {
    return fetch(request);
  }
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new ZoriHq({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { ZoriHq } from "zorihq";

const sdk = new ZoriHq({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `ZORIHQ_DEBUG` to true.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=zorihq&utm_campaign=typescript)

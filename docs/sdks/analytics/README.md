# Analytics
(*analytics*)

## Overview

### Available Operations

* [getApiV1AnalyticsEventsFilterOptions](#getapiv1analyticseventsfilteroptions) - Get event filter options
* [getApiV1AnalyticsEventsRecent](#getapiv1analyticseventsrecent) - Get recent events
* [getApiV1AnalyticsRetentionChurnRate](#getapiv1analyticsretentionchurnrate) - Get churn rate
* [getApiV1AnalyticsRetentionCohorts](#getapiv1analyticsretentioncohorts) - Get cohort analysis
* [getApiV1AnalyticsTilesBounceRate](#getapiv1analyticstilesbouncerate) - Get bounce rate tile
* [getApiV1AnalyticsTilesDau](#getapiv1analyticstilesdau) - Get daily active users tile
* [getApiV1AnalyticsTilesMau](#getapiv1analyticstilesmau) - Get monthly active users tile
* [getApiV1AnalyticsTilesPagesPerSession](#getapiv1analyticstilespagespersession) - Get pages per session tile
* [getApiV1AnalyticsTilesReturnRate](#getapiv1analyticstilesreturnrate) - Get return rate tile
* [getApiV1AnalyticsTilesSessionDuration](#getapiv1analyticstilessessionduration) - Get session duration tile
* [getApiV1AnalyticsTilesTimeBetweenVisits](#getapiv1analyticstilestimebetweenvisits) - Get time between visits tile
* [getApiV1AnalyticsTilesTrafficByCountry](#getapiv1analyticstilestrafficbycountry) - Get traffic by country
* [getApiV1AnalyticsTilesTrafficByReferer](#getapiv1analyticstilestrafficbyreferer) - Get traffic by referer
* [getApiV1AnalyticsTilesTrafficByUtm](#getapiv1analyticstilestrafficbyutm) - Get traffic by UTM parameters
* [getApiV1AnalyticsTilesUniqueSessions](#getapiv1analyticstilesuniquesessions) - Get unique sessions tile
* [getApiV1AnalyticsTilesUniqueVisitors](#getapiv1analyticstilesuniquevisitors) - Get unique visitors tile
* [getApiV1AnalyticsTilesWau](#getapiv1analyticstileswau) - Get weekly active users tile
* [getApiV1AnalyticsTimeline](#getapiv1analyticstimeline) - Get unique visitors timeline
* [getApiV1AnalyticsVisitorsDevice](#getapiv1analyticsvisitorsdevice) - Get visitors by device type
* [postApiV1AnalyticsVisitorsIdentify](#postapiv1analyticsvisitorsidentify) - Manually identify a visitor
* [getApiV1AnalyticsVisitorsProfile](#getapiv1analyticsvisitorsprofile) - Get visitor profile
* [getApiV1AnalyticsVisitorsTop](#getapiv1analyticsvisitorstop) - Get top visitors with payment data

## getApiV1AnalyticsEventsFilterOptions

Get unique traffic origins, page paths, and event names to populate filter dropdowns

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/events/filter-options" method="get" path="/api/v1/analytics/events/filter-options" -->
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsEventsFilterOptions } from "zorihq/funcs/analyticsGetApiV1AnalyticsEventsFilterOptions.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsEventsFilterOptions(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsEventsFilterOptions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsEventsFilterOptionsRequest](../../models/operations/getapiv1analyticseventsfilteroptionsrequest.md)                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesEventFilterOptionsResponse](../../models/typeseventfilteroptionsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsEventsRecent

Get a list of recent events with optional filters (visitor_id, user_id, external_id, traffic_origin, page_path, event_name)

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/events/recent" method="get" path="/api/v1/analytics/events/recent" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsEventsRecent({
    customerId: "cus_xyz789",
    eventName: "page_view,click",
    externalId: "ext_789",
    pagePath: "/pricing",
    projectId: "proj_123",
    referrer: "https://google.com",
    trafficOrigin: "google.com",
    userId: "user_456",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsEventsRecent } from "zorihq/funcs/analyticsGetApiV1AnalyticsEventsRecent.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsEventsRecent(zoriHq, {
    customerId: "cus_xyz789",
    eventName: "page_view,click",
    externalId: "ext_789",
    pagePath: "/pricing",
    projectId: "proj_123",
    referrer: "https://google.com",
    trafficOrigin: "google.com",
    userId: "user_456",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsEventsRecent failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsEventsRecentRequest](../../models/operations/getapiv1analyticseventsrecentrequest.md)                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesRecentEventsResponse](../../models/typesrecenteventsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsRetentionChurnRate

Get metrics about user churn based on inactivity threshold

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/retention/churn-rate" method="get" path="/api/v1/analytics/retention/churn-rate" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsRetentionChurnRate({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsRetentionChurnRate } from "zorihq/funcs/analyticsGetApiV1AnalyticsRetentionChurnRate.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsRetentionChurnRate(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsRetentionChurnRate failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsRetentionChurnRateRequest](../../models/operations/getapiv1analyticsretentionchurnraterequest.md)                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesChurnRateResponse](../../models/typeschurnrateresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsRetentionCohorts

Get cohort retention analysis showing how user groups retain over time

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/retention/cohorts" method="get" path="/api/v1/analytics/retention/cohorts" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsRetentionCohorts({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsRetentionCohorts } from "zorihq/funcs/analyticsGetApiV1AnalyticsRetentionCohorts.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsRetentionCohorts(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsRetentionCohorts failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsRetentionCohortsRequest](../../models/operations/getapiv1analyticsretentioncohortsrequest.md)                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesCohortAnalysisResponse](../../models/typescohortanalysisresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesBounceRate

Get bounce rate percentage for current period compared to the previous period

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/bounce-rate" method="get" path="/api/v1/analytics/tiles/bounce-rate" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesBounceRate({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesBounceRate } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesBounceRate.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesBounceRate(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesBounceRate failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesBounceRateRequest](../../models/operations/getapiv1analyticstilesbounceraterequest.md)                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesBounceRateResponse](../../models/tilesbouncerateresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesDau

Get daily active user count (last 24h) compared to the previous day

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/dau" method="get" path="/api/v1/analytics/tiles/dau" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesDau({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesDau } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesDau.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesDau(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesDau failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesDauRequest](../../models/operations/getapiv1analyticstilesdaurequest.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesDAUResponse](../../models/tilesdauresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesMau

Get monthly active user count (last 30 days) compared to the previous month

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/mau" method="get" path="/api/v1/analytics/tiles/mau" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesMau({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesMau } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesMau.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesMau(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesMau failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesMauRequest](../../models/operations/getapiv1analyticstilesmaurequest.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesMAUResponse](../../models/tilesmauresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesPagesPerSession

Get average number of pages viewed per session for current period compared to the previous period

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/pages-per-session" method="get" path="/api/v1/analytics/tiles/pages-per-session" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesPagesPerSession({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesPagesPerSession } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesPagesPerSession.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesPagesPerSession(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesPagesPerSession failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesPagesPerSessionRequest](../../models/operations/getapiv1analyticstilespagespersessionrequest.md)                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesPagesPerSessionResponse](../../models/tilespagespersessionresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesReturnRate

Get percentage of visitors with more than one session for current period compared to the previous period

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/return-rate" method="get" path="/api/v1/analytics/tiles/return-rate" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesReturnRate({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesReturnRate } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesReturnRate.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesReturnRate(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesReturnRate failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesReturnRateRequest](../../models/operations/getapiv1analyticstilesreturnraterequest.md)                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesReturnRateResponse](../../models/tilesreturnrateresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesSessionDuration

Get average session duration in seconds for current period compared to the previous period

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/session-duration" method="get" path="/api/v1/analytics/tiles/session-duration" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesSessionDuration({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesSessionDuration } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesSessionDuration.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesSessionDuration(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesSessionDuration failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesSessionDurationRequest](../../models/operations/getapiv1analyticstilessessiondurationrequest.md)                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesSessionDurationResponse](../../models/tilessessiondurationresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesTimeBetweenVisits

Get average hours between consecutive visits per visitor for current period compared to the previous period

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/time-between-visits" method="get" path="/api/v1/analytics/tiles/time-between-visits" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesTimeBetweenVisits({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesTimeBetweenVisits } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesTimeBetweenVisits.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesTimeBetweenVisits(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesTimeBetweenVisits failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesTimeBetweenVisitsRequest](../../models/operations/getapiv1analyticstilestimebetweenvisitsrequest.md)                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesTimeBetweenVisitsResponse](../../models/tilestimebetweenvisitsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesTrafficByCountry

Get unique visitor counts grouped by country code

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/traffic-by-country" method="get" path="/api/v1/analytics/tiles/traffic-by-country" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesTrafficByCountry({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesTrafficByCountry } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesTrafficByCountry.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesTrafficByCountry(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesTrafficByCountry failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesTrafficByCountryRequest](../../models/operations/getapiv1analyticstilestrafficbycountryrequest.md)                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesCountryTrafficSourceResponse](../../models/tilescountrytrafficsourceresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesTrafficByReferer

Get unique visitor counts grouped by referrer domain (traffic source)

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/traffic-by-referer" method="get" path="/api/v1/analytics/tiles/traffic-by-referer" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesTrafficByReferer({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesTrafficByReferer } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesTrafficByReferer.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesTrafficByReferer(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesTrafficByReferer failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesTrafficByRefererRequest](../../models/operations/getapiv1analyticstilestrafficbyrefererrequest.md)                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesRefererTrafficSourceResponse](../../models/tilesreferertrafficsourceresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesTrafficByUtm

Get unique visitor counts grouped by UTM source, medium, and campaign

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/traffic-by-utm" method="get" path="/api/v1/analytics/tiles/traffic-by-utm" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesTrafficByUtm({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesTrafficByUtm } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesTrafficByUtm.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesTrafficByUtm(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesTrafficByUtm failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesTrafficByUtmRequest](../../models/operations/getapiv1analyticstilestrafficbyutmrequest.md)                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesUTMTrafficSourceResponse](../../models/tilesutmtrafficsourceresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesUniqueSessions

Get unique session count for current period compared to the previous period

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/unique-sessions" method="get" path="/api/v1/analytics/tiles/unique-sessions" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesUniqueSessions({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesUniqueSessions } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesUniqueSessions.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesUniqueSessions(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesUniqueSessions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesUniqueSessionsRequest](../../models/operations/getapiv1analyticstilesuniquesessionsrequest.md)                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesUniqueSessionsResponse](../../models/tilesuniquesessionsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesUniqueVisitors

Get unique visitor count for current period compared to the previous period

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/unique-visitors" method="get" path="/api/v1/analytics/tiles/unique-visitors" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesUniqueVisitors({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesUniqueVisitors } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesUniqueVisitors.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesUniqueVisitors(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesUniqueVisitors failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesUniqueVisitorsRequest](../../models/operations/getapiv1analyticstilesuniquevisitorsrequest.md)                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesUniqueVisitorsResponse](../../models/tilesuniquevisitorsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTilesWau

Get weekly active user count (last 7 days) compared to the previous week

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/tiles/wau" method="get" path="/api/v1/analytics/tiles/wau" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTilesWau({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTilesWau } from "zorihq/funcs/analyticsGetApiV1AnalyticsTilesWau.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTilesWau(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTilesWau failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTilesWauRequest](../../models/operations/getapiv1analyticstileswaurequest.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesWAUResponse](../../models/tileswauresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsTimeline

Get unique visitor counts over time, split by mobile and desktop devices for chart visualization

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/timeline" method="get" path="/api/v1/analytics/timeline" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsTimeline({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsTimeline } from "zorihq/funcs/analyticsGetApiV1AnalyticsTimeline.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsTimeline(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsTimeline failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsTimelineRequest](../../models/operations/getapiv1analyticstimelinerequest.md)                                                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TilesTimelineTileResponse](../../models/tilestimelinetileresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsVisitorsDevice

Get visitor counts grouped by device type (mobile, desktop, tablet) over a specified time range

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/visitors/device" method="get" path="/api/v1/analytics/visitors/device" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsVisitorsDevice({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsVisitorsDevice } from "zorihq/funcs/analyticsGetApiV1AnalyticsVisitorsDevice.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsVisitorsDevice(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsVisitorsDevice failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsVisitorsDeviceRequest](../../models/operations/getapiv1analyticsvisitorsdevicerequest.md)                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesVisitorsByDeviceResponse](../../models/typesvisitorsbydeviceresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## postApiV1AnalyticsVisitorsIdentify

Manually identify a visitor by updating their profile information from the dashboard

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/api/v1/analytics/visitors/identify" method="post" path="/api/v1/analytics/visitors/identify" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.postApiV1AnalyticsVisitorsIdentify({
    projectId: "<id>",
    visitorId: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsPostApiV1AnalyticsVisitorsIdentify } from "zorihq/funcs/analyticsPostApiV1AnalyticsVisitorsIdentify.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsPostApiV1AnalyticsVisitorsIdentify(zoriHq, {
    projectId: "<id>",
    visitorId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsPostApiV1AnalyticsVisitorsIdentify failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [models.TypesManualIdentifyRequest](../../models/typesmanualidentifyrequest.md)                                                                                                | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesManualIdentifyResponse](../../models/typesmanualidentifyresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsVisitorsProfile

Get detailed information about a specific visitor including their event history and aggregated statistics

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/visitors/profile" method="get" path="/api/v1/analytics/visitors/profile" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsVisitorsProfile({
    customerId: "cus_xyz789",
    projectId: "proj_123",
    visitorId: "visitor_abc123",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsVisitorsProfile } from "zorihq/funcs/analyticsGetApiV1AnalyticsVisitorsProfile.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsVisitorsProfile(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsVisitorsProfile failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsVisitorsProfileRequest](../../models/operations/getapiv1analyticsvisitorsprofilerequest.md)                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesVisitorProfileResponse](../../models/typesvisitorprofileresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1AnalyticsVisitorsTop

Get top visitors grouped by identified information (user_id, external_id, email) with payment metrics including revenue, distinct payments, and time to first purchase

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/analytics/visitors/top" method="get" path="/api/v1/analytics/visitors/top" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsVisitorsTop({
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

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { analyticsGetApiV1AnalyticsVisitorsTop } from "zorihq/funcs/analyticsGetApiV1AnalyticsVisitorsTop.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await analyticsGetApiV1AnalyticsVisitorsTop(zoriHq, {
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("analyticsGetApiV1AnalyticsVisitorsTop failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1AnalyticsVisitorsTopRequest](../../models/operations/getapiv1analyticsvisitorstoprequest.md)                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesTopVisitorsResponse](../../models/typestopvisitorsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |
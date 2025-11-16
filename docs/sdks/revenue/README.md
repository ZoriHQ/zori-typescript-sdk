# Revenue
(*revenue*)

## Overview

### Available Operations

* [getApiV1RevenueAttributionOrigin](#getapiv1revenueattributionorigin) - Get revenue attribution by traffic origin
* [getApiV1RevenueAttributionUtm](#getapiv1revenueattributionutm) - Get revenue attribution by UTM parameters
* [postApiV1RevenueCohortMetrics](#postapiv1revenuecohortmetrics) - Get cohort revenue metrics
* [getApiV1RevenueConversionMetrics](#getapiv1revenueconversionmetrics) - Get conversion metrics
* [getApiV1RevenueCustomersProfile](#getapiv1revenuecustomersprofile) - Get customer revenue profile
* [getApiV1RevenueCustomersTop](#getapiv1revenuecustomerstop) - Get top revenue customers
* [getApiV1RevenueDashboard](#getapiv1revenuedashboard) - Get revenue dashboard
* [getApiV1RevenueTimeline](#getapiv1revenuetimeline) - Get revenue timeline

## getApiV1RevenueAttributionOrigin

Get revenue metrics grouped by traffic origin (referrer domain) using first-touch attribution

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/revenue/attribution/origin" method="get" path="/api/v1/revenue/attribution/origin" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.getApiV1RevenueAttributionOrigin({
    projectId: "<id>",
    timeRange: "last_hour",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { revenueGetApiV1RevenueAttributionOrigin } from "zorihq/funcs/revenueGetApiV1RevenueAttributionOrigin.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenueGetApiV1RevenueAttributionOrigin(zoriHq, {
    projectId: "<id>",
    timeRange: "last_hour",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenueGetApiV1RevenueAttributionOrigin failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1RevenueAttributionOriginRequest](../../models/operations/getapiv1revenueattributionoriginrequest.md)                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesAttributionByOriginResponse](../../models/typesattributionbyoriginresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1RevenueAttributionUtm

Get revenue metrics grouped by UTM source, medium, or campaign using first-touch attribution

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/revenue/attribution/utm" method="get" path="/api/v1/revenue/attribution/utm" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.getApiV1RevenueAttributionUtm({
    projectId: "<id>",
    timeRange: "last_7_days",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { revenueGetApiV1RevenueAttributionUtm } from "zorihq/funcs/revenueGetApiV1RevenueAttributionUtm.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenueGetApiV1RevenueAttributionUtm(zoriHq, {
    projectId: "<id>",
    timeRange: "last_7_days",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenueGetApiV1RevenueAttributionUtm failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1RevenueAttributionUtmRequest](../../models/operations/getapiv1revenueattributionutmrequest.md)                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesAttributionByUTMResponse](../../models/typesattributionbyutmresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## postApiV1RevenueCohortMetrics

Analyze revenue metrics for a specific cohort of visitors, including total revenue, conversion rates, and time to first purchase

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/api/v1/revenue/cohort/metrics" method="post" path="/api/v1/revenue/cohort/metrics" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.postApiV1RevenueCohortMetrics({
    projectId: "<id>",
    visitorIds: [],
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { revenuePostApiV1RevenueCohortMetrics } from "zorihq/funcs/revenuePostApiV1RevenueCohortMetrics.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenuePostApiV1RevenueCohortMetrics(zoriHq, {
    projectId: "<id>",
    visitorIds: [],
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenuePostApiV1RevenueCohortMetrics failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [models.TypesCohortRevenueMetricsRequest](../../models/typescohortrevenuemetricsrequest.md)                                                                                    | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesCohortRevenueMetricsResponse](../../models/typescohortrevenuemetricsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1RevenueConversionMetrics

Get conversion funnel metrics including conversion rate, time to purchase, and customer lifetime value

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/revenue/conversion/metrics" method="get" path="/api/v1/revenue/conversion/metrics" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.getApiV1RevenueConversionMetrics({
    projectId: "<id>",
    timeRange: "last_hour",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { revenueGetApiV1RevenueConversionMetrics } from "zorihq/funcs/revenueGetApiV1RevenueConversionMetrics.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenueGetApiV1RevenueConversionMetrics(zoriHq, {
    projectId: "<id>",
    timeRange: "last_hour",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenueGetApiV1RevenueConversionMetrics failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1RevenueConversionMetricsRequest](../../models/operations/getapiv1revenueconversionmetricsrequest.md)                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesConversionMetricsResponse](../../models/typesconversionmetricsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1RevenueCustomersProfile

Get detailed revenue information for a specific customer including payment history and attribution

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/revenue/customers/profile" method="get" path="/api/v1/revenue/customers/profile" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.getApiV1RevenueCustomersProfile({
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
import { revenueGetApiV1RevenueCustomersProfile } from "zorihq/funcs/revenueGetApiV1RevenueCustomersProfile.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenueGetApiV1RevenueCustomersProfile(zoriHq, {
    projectId: "<id>",
    visitorId: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenueGetApiV1RevenueCustomersProfile failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1RevenueCustomersProfileRequest](../../models/operations/getapiv1revenuecustomersprofilerequest.md)                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesCustomerProfileResponse](../../models/typescustomerprofileresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1RevenueCustomersTop

Get a list of customers ranked by total revenue

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/revenue/customers/top" method="get" path="/api/v1/revenue/customers/top" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.getApiV1RevenueCustomersTop({
    projectId: "<id>",
    timeRange: "last_7_days",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { revenueGetApiV1RevenueCustomersTop } from "zorihq/funcs/revenueGetApiV1RevenueCustomersTop.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenueGetApiV1RevenueCustomersTop(zoriHq, {
    projectId: "<id>",
    timeRange: "last_7_days",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenueGetApiV1RevenueCustomersTop failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1RevenueCustomersTopRequest](../../models/operations/getapiv1revenuecustomerstoprequest.md)                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesTopCustomersResponse](../../models/typestopcustomersresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1RevenueDashboard

Get key revenue metrics including total revenue, conversion rate, and average order value

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/revenue/dashboard" method="get" path="/api/v1/revenue/dashboard" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.getApiV1RevenueDashboard({
    projectId: "<id>",
    timeRange: "last_hour",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { revenueGetApiV1RevenueDashboard } from "zorihq/funcs/revenueGetApiV1RevenueDashboard.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenueGetApiV1RevenueDashboard(zoriHq, {
    projectId: "<id>",
    timeRange: "last_hour",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenueGetApiV1RevenueDashboard failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1RevenueDashboardRequest](../../models/operations/getapiv1revenuedashboardrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesDashboardResponse](../../models/typesdashboardresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1RevenueTimeline

Get revenue metrics over time for chart visualization

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/revenue/timeline" method="get" path="/api/v1/revenue/timeline" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.revenue.getApiV1RevenueTimeline({
    projectId: "<id>",
    timeRange: "last_hour",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { revenueGetApiV1RevenueTimeline } from "zorihq/funcs/revenueGetApiV1RevenueTimeline.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await revenueGetApiV1RevenueTimeline(zoriHq, {
    projectId: "<id>",
    timeRange: "last_hour",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("revenueGetApiV1RevenueTimeline failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1RevenueTimelineRequest](../../models/operations/getapiv1revenuetimelinerequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesTimelineResponse](../../models/typestimelineresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |
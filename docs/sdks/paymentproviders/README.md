# PaymentProviders
(*paymentProviders*)

## Overview

### Available Operations

* [getApiV1PaymentProviders](#getapiv1paymentproviders) - List payment providers
* [postApiV1PaymentProviders](#postapiv1paymentproviders) - Create a new payment provider
* [getApiV1PaymentProvidersInstructions](#getapiv1paymentprovidersinstructions) - Get provider connection instructions
* [getApiV1PaymentProvidersStripeAppCallback](#getapiv1paymentprovidersstripeappcallback) - Handle Stripe App OAuth callback
* [deleteApiV1PaymentProvidersId](#deleteapiv1paymentprovidersid) - Delete a payment provider
* [getApiV1PaymentProvidersId](#getapiv1paymentprovidersid) - Get a payment provider
* [putApiV1PaymentProvidersId](#putapiv1paymentprovidersid) - Update a payment provider

## getApiV1PaymentProviders

Get all payment providers for the organization

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/payment-providers" method="get" path="/api/v1/payment-providers" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.paymentProviders.getApiV1PaymentProviders();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { paymentProvidersGetApiV1PaymentProviders } from "zorihq/funcs/paymentProvidersGetApiV1PaymentProviders.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await paymentProvidersGetApiV1PaymentProviders(zoriHq);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("paymentProvidersGetApiV1PaymentProviders failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1PaymentProvidersRequest](../../models/operations/getapiv1paymentprovidersrequest.md)                                                                       | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesListPaymentProvidersResponse](../../models/typeslistpaymentprovidersresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## postApiV1PaymentProviders

Connect a new payment provider to a project

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/api/v1/payment-providers" method="post" path="/api/v1/payment-providers" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.paymentProviders.postApiV1PaymentProviders({
    apiKey: "sk_test_xxxxx",
    projectId: "550e8400-e29b-41d4-a716-446655440000",
    providerType: "stripe",
    webhookSecret: "whsec_xxxxx",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { paymentProvidersPostApiV1PaymentProviders } from "zorihq/funcs/paymentProvidersPostApiV1PaymentProviders.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await paymentProvidersPostApiV1PaymentProviders(zoriHq, {
    apiKey: "sk_test_xxxxx",
    projectId: "550e8400-e29b-41d4-a716-446655440000",
    providerType: "stripe",
    webhookSecret: "whsec_xxxxx",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("paymentProvidersPostApiV1PaymentProviders failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [models.TypesCreatePaymentProviderRequest](../../models/typescreatepaymentproviderrequest.md)                                                                                  | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesPaymentProviderResponse](../../models/typespaymentproviderresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1PaymentProvidersInstructions

Get instructions for connecting a payment provider (OAuth URL or manual credentials)

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/payment-providers/instructions" method="get" path="/api/v1/payment-providers/instructions" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.paymentProviders.getApiV1PaymentProvidersInstructions({
    providerType: "stripe",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { paymentProvidersGetApiV1PaymentProvidersInstructions } from "zorihq/funcs/paymentProvidersGetApiV1PaymentProvidersInstructions.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await paymentProvidersGetApiV1PaymentProvidersInstructions(zoriHq, {
    providerType: "stripe",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("paymentProvidersGetApiV1PaymentProvidersInstructions failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1PaymentProvidersInstructionsRequest](../../models/operations/getapiv1paymentprovidersinstructionsrequest.md)                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesProviderInstructionsResponse](../../models/typesproviderinstructionsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1PaymentProvidersStripeAppCallback

Handle the OAuth redirect from Stripe App installation and create payment provider

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/payment-providers/stripe/app/callback" method="get" path="/api/v1/payment-providers/stripe/app/callback" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.paymentProviders.getApiV1PaymentProvidersStripeAppCallback({
    code: "<value>",
    state: "Rhode Island",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { paymentProvidersGetApiV1PaymentProvidersStripeAppCallback } from "zorihq/funcs/paymentProvidersGetApiV1PaymentProvidersStripeAppCallback.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await paymentProvidersGetApiV1PaymentProvidersStripeAppCallback(zoriHq, {
    code: "<value>",
    state: "Rhode Island",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("paymentProvidersGetApiV1PaymentProvidersStripeAppCallback failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1PaymentProvidersStripeAppCallbackRequest](../../models/operations/getapiv1paymentprovidersstripeappcallbackrequest.md)                                     | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesStripeConnectCallbackResponse](../../models/typesstripeconnectcallbackresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## deleteApiV1PaymentProvidersId

Disconnect a payment provider from a project

### Example Usage

<!-- UsageSnippet language="typescript" operationID="delete_/api/v1/payment-providers/{id}" method="delete" path="/api/v1/payment-providers/{id}" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.paymentProviders.deleteApiV1PaymentProvidersId({
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { paymentProvidersDeleteApiV1PaymentProvidersId } from "zorihq/funcs/paymentProvidersDeleteApiV1PaymentProvidersId.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await paymentProvidersDeleteApiV1PaymentProvidersId(zoriHq, {
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("paymentProvidersDeleteApiV1PaymentProvidersId failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.DeleteApiV1PaymentProvidersIdRequest](../../models/operations/deleteapiv1paymentprovidersidrequest.md)                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[{ [k: string]: string }](../../models/.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1PaymentProvidersId

Get a single payment provider by ID

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/payment-providers/{id}" method="get" path="/api/v1/payment-providers/{id}" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.paymentProviders.getApiV1PaymentProvidersId({
    id: "<id>",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { paymentProvidersGetApiV1PaymentProvidersId } from "zorihq/funcs/paymentProvidersGetApiV1PaymentProvidersId.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await paymentProvidersGetApiV1PaymentProvidersId(zoriHq, {
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("paymentProvidersGetApiV1PaymentProvidersId failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1PaymentProvidersIdRequest](../../models/operations/getapiv1paymentprovidersidrequest.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesPaymentProviderResponse](../../models/typespaymentproviderresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## putApiV1PaymentProvidersId

Update payment provider credentials or settings

### Example Usage

<!-- UsageSnippet language="typescript" operationID="put_/api/v1/payment-providers/{id}" method="put" path="/api/v1/payment-providers/{id}" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.paymentProviders.putApiV1PaymentProvidersId({
    id: "<id>",
    body: {
      apiKey: "sk_test_xxxxx",
      isActive: true,
      webhookSecret: "whsec_xxxxx",
    },
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { paymentProvidersPutApiV1PaymentProvidersId } from "zorihq/funcs/paymentProvidersPutApiV1PaymentProvidersId.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await paymentProvidersPutApiV1PaymentProvidersId(zoriHq, {
    id: "<id>",
    body: {
      apiKey: "sk_test_xxxxx",
      isActive: true,
      webhookSecret: "whsec_xxxxx",
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("paymentProvidersPutApiV1PaymentProvidersId failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PutApiV1PaymentProvidersIdRequest](../../models/operations/putapiv1paymentprovidersidrequest.md)                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesPaymentProviderResponse](../../models/typespaymentproviderresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |
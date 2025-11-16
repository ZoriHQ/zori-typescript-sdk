# Authentication
(*authentication*)

## Overview

### Available Operations

* [postApiV1AuthLogin](#postapiv1authlogin) - Login to OSS deployment

## postApiV1AuthLogin

Authenticate with admin credentials and receive a JWT token (OSS mode only)

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/api/v1/auth/login" method="post" path="/api/v1/auth/login" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.authentication.postApiV1AuthLogin({
    password: "DMo12Mxu4PYpczS",
    username: "Hettie.Stanton",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { authenticationPostApiV1AuthLogin } from "zorihq/funcs/authenticationPostApiV1AuthLogin.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await authenticationPostApiV1AuthLogin(zoriHq, {
    password: "DMo12Mxu4PYpczS",
    username: "Hettie.Stanton",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("authenticationPostApiV1AuthLogin failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [models.TypesLoginRequest](../../models/typesloginrequest.md)                                                                                                                  | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.TypesLoginResponse](../../models/typesloginresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |
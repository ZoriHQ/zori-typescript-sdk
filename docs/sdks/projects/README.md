# Projects
(*projects*)

## Overview

### Available Operations

* [postApiV1Projects](#postapiv1projects) - Create a new project
* [getApiV1ProjectsList](#getapiv1projectslist) - List organization projects
* [deleteApiV1ProjectsId](#deleteapiv1projectsid) - Delete a project
* [getApiV1ProjectsId](#getapiv1projectsid) - Get a project
* [putApiV1ProjectsId](#putapiv1projectsid) - Update a project

## postApiV1Projects

Create a new project for the authenticated user's organization

### Example Usage

<!-- UsageSnippet language="typescript" operationID="post_/api/v1/projects" method="post" path="/api/v1/projects" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.projects.postApiV1Projects({
    allowLocalhost: false,
    name: "My Awesome Project",
    websiteUrl: "https://example.com",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { projectsPostApiV1Projects } from "zorihq/funcs/projectsPostApiV1Projects.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await projectsPostApiV1Projects(zoriHq, {
    allowLocalhost: false,
    name: "My Awesome Project",
    websiteUrl: "https://example.com",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("projectsPostApiV1Projects failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [models.TypesCreateProjectRequest](../../models/typescreateprojectrequest.md)                                                                                                  | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ServicesProjectResponse](../../models/servicesprojectresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1ProjectsList

Get a list of all projects belonging to the authenticated user's organization

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/projects/list" method="get" path="/api/v1/projects/list" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.projects.getApiV1ProjectsList();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ZoriHqCore } from "zorihq/core.js";
import { projectsGetApiV1ProjectsList } from "zorihq/funcs/projectsGetApiV1ProjectsList.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await projectsGetApiV1ProjectsList(zoriHq);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("projectsGetApiV1ProjectsList failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ServicesListProjectsResponse](../../models/serviceslistprojectsresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## deleteApiV1ProjectsId

Delete a project and all its associated data

### Example Usage

<!-- UsageSnippet language="typescript" operationID="delete_/api/v1/projects/{id}" method="delete" path="/api/v1/projects/{id}" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.projects.deleteApiV1ProjectsId({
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
import { projectsDeleteApiV1ProjectsId } from "zorihq/funcs/projectsDeleteApiV1ProjectsId.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await projectsDeleteApiV1ProjectsId(zoriHq, {
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("projectsDeleteApiV1ProjectsId failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.DeleteApiV1ProjectsIdRequest](../../models/operations/deleteapiv1projectsidrequest.md)                                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[{ [k: string]: string }](../../models/.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## getApiV1ProjectsId

Get a single project by its ID

### Example Usage

<!-- UsageSnippet language="typescript" operationID="get_/api/v1/projects/{id}" method="get" path="/api/v1/projects/{id}" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.projects.getApiV1ProjectsId({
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
import { projectsGetApiV1ProjectsId } from "zorihq/funcs/projectsGetApiV1ProjectsId.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await projectsGetApiV1ProjectsId(zoriHq, {
    id: "<id>",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("projectsGetApiV1ProjectsId failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetApiV1ProjectsIdRequest](../../models/operations/getapiv1projectsidrequest.md)                                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ServicesProjectResponse](../../models/servicesprojectresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |

## putApiV1ProjectsId

Update an existing project's details

### Example Usage

<!-- UsageSnippet language="typescript" operationID="put_/api/v1/projects/{id}" method="put" path="/api/v1/projects/{id}" -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.projects.putApiV1ProjectsId({
    id: "<id>",
    body: {
      allowLocalhost: true,
      name: "Updated Project Name",
      websiteUrl: "https://updated-example.com",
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
import { projectsPutApiV1ProjectsId } from "zorihq/funcs/projectsPutApiV1ProjectsId.js";

// Use `ZoriHqCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const zoriHq = new ZoriHqCore({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const res = await projectsPutApiV1ProjectsId(zoriHq, {
    id: "<id>",
    body: {
      allowLocalhost: true,
      name: "Updated Project Name",
      websiteUrl: "https://updated-example.com",
    },
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("projectsPutApiV1ProjectsId failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.PutApiV1ProjectsIdRequest](../../models/operations/putapiv1projectsidrequest.md)                                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[models.ServicesProjectResponse](../../models/servicesprojectresponse.md)\>**

### Errors

| Error Type                | Status Code               | Content Type              |
| ------------------------- | ------------------------- | ------------------------- |
| errors.ZoriHqDefaultError | 4XX, 5XX                  | \*/\*                     |
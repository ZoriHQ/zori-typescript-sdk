# PutApiV1ProjectsIdRequest

## Example Usage

```typescript
import { PutApiV1ProjectsIdRequest } from "zorihq/models/operations";

let value: PutApiV1ProjectsIdRequest = {
  id: "<id>",
  body: {
    allowLocalhost: true,
    name: "Updated Project Name",
    websiteUrl: "https://updated-example.com",
  },
};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `id`                                                                          | *string*                                                                      | :heavy_check_mark:                                                            | Project ID                                                                    |
| `body`                                                                        | [models.TypesUpdateProjectRequest](../../models/typesupdateprojectrequest.md) | :heavy_check_mark:                                                            | Project update details                                                        |
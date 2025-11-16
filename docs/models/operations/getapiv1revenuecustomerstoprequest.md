# GetApiV1RevenueCustomersTopRequest

## Example Usage

```typescript
import { GetApiV1RevenueCustomersTopRequest } from "zorihq/models/operations";

let value: GetApiV1RevenueCustomersTopRequest = {
  projectId: "<id>",
  timeRange: "last_90_days",
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `projectId`                                                                                                        | *string*                                                                                                           | :heavy_check_mark:                                                                                                 | Project ID                                                                                                         |
| `timeRange`                                                                                                        | [operations.GetApiV1RevenueCustomersTopTimeRange](../../models/operations/getapiv1revenuecustomerstoptimerange.md) | :heavy_check_mark:                                                                                                 | Time range                                                                                                         |
| `limit`                                                                                                            | *number*                                                                                                           | :heavy_minus_sign:                                                                                                 | Maximum number of customers to return (default: 50)                                                                |
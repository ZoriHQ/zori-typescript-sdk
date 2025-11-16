# GetApiV1RevenueAttributionOriginRequest

## Example Usage

```typescript
import { GetApiV1RevenueAttributionOriginRequest } from "zorihq/models/operations";

let value: GetApiV1RevenueAttributionOriginRequest = {
  projectId: "<id>",
  timeRange: "last_30_days",
};
```

## Fields

| Field                                                                                                                        | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `projectId`                                                                                                                  | *string*                                                                                                                     | :heavy_check_mark:                                                                                                           | Project ID                                                                                                                   |
| `timeRange`                                                                                                                  | [operations.GetApiV1RevenueAttributionOriginTimeRange](../../models/operations/getapiv1revenueattributionorigintimerange.md) | :heavy_check_mark:                                                                                                           | Time range                                                                                                                   |
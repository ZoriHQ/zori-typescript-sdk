# GetApiV1RevenueTimelineRequest

## Example Usage

```typescript
import { GetApiV1RevenueTimelineRequest } from "zorihq/models/operations";

let value: GetApiV1RevenueTimelineRequest = {
  projectId: "<id>",
  timeRange: "last_90_days",
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `projectId`                                                                                                | *string*                                                                                                   | :heavy_check_mark:                                                                                         | Project ID                                                                                                 |
| `timeRange`                                                                                                | [operations.GetApiV1RevenueTimelineTimeRange](../../models/operations/getapiv1revenuetimelinetimerange.md) | :heavy_check_mark:                                                                                         | Time range                                                                                                 |
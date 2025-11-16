# GetApiV1RevenueDashboardRequest

## Example Usage

```typescript
import { GetApiV1RevenueDashboardRequest } from "zorihq/models/operations";

let value: GetApiV1RevenueDashboardRequest = {
  projectId: "<id>",
  timeRange: "today",
};
```

## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `projectId`                                                                                                  | *string*                                                                                                     | :heavy_check_mark:                                                                                           | Project ID                                                                                                   |
| `timeRange`                                                                                                  | [operations.GetApiV1RevenueDashboardTimeRange](../../models/operations/getapiv1revenuedashboardtimerange.md) | :heavy_check_mark:                                                                                           | Time range                                                                                                   |
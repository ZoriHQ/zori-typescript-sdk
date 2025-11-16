# GetApiV1RevenueConversionMetricsRequest

## Example Usage

```typescript
import { GetApiV1RevenueConversionMetricsRequest } from "zorihq/models/operations";

let value: GetApiV1RevenueConversionMetricsRequest = {
  projectId: "<id>",
  timeRange: "last_7_days",
};
```

## Fields

| Field                                                                                                                        | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `projectId`                                                                                                                  | *string*                                                                                                                     | :heavy_check_mark:                                                                                                           | Project ID                                                                                                                   |
| `timeRange`                                                                                                                  | [operations.GetApiV1RevenueConversionMetricsTimeRange](../../models/operations/getapiv1revenueconversionmetricstimerange.md) | :heavy_check_mark:                                                                                                           | Time range                                                                                                                   |
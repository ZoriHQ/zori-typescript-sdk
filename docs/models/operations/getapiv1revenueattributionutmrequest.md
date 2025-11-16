# GetApiV1RevenueAttributionUtmRequest

## Example Usage

```typescript
import { GetApiV1RevenueAttributionUtmRequest } from "zorihq/models/operations";

let value: GetApiV1RevenueAttributionUtmRequest = {
  projectId: "<id>",
  timeRange: "last_hour",
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `projectId`                                                                                                            | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | Project ID                                                                                                             |
| `timeRange`                                                                                                            | [operations.GetApiV1RevenueAttributionUtmTimeRange](../../models/operations/getapiv1revenueattributionutmtimerange.md) | :heavy_check_mark:                                                                                                     | Time range                                                                                                             |
| `utmType`                                                                                                              | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | UTM type: source, medium, or campaign (default: source)                                                                |
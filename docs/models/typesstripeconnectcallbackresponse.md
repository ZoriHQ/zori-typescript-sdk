# TypesStripeConnectCallbackResponse

## Example Usage

```typescript
import { TypesStripeConnectCallbackResponse } from "zorihq/models";

let value: TypesStripeConnectCallbackResponse = {
  backfillStatus: "started",
  message: "Successfully connected Stripe account",
  provider: {
    createdAt: "2024-01-15T10:30:00Z",
    id: "550e8400-e29b-41d4-a716-446655440000",
    isActive: true,
    lastSyncedAt: "2024-01-15T10:30:00Z",
    organizationId: "770e8400-e29b-41d4-a716-446655440002",
    projectId: "660e8400-e29b-41d4-a716-446655440001",
    providerType: "stripe",
    updatedAt: "2024-01-15T10:30:00Z",
  },
  success: true,
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      | Example                                                                          |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `backfillStatus`                                                                 | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              | started                                                                          |
| `message`                                                                        | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              | Successfully connected Stripe account                                            |
| `provider`                                                                       | [models.TypesPaymentProviderResponse](../models/typespaymentproviderresponse.md) | :heavy_minus_sign:                                                               | N/A                                                                              |                                                                                  |
| `success`                                                                        | *boolean*                                                                        | :heavy_minus_sign:                                                               | N/A                                                                              | true                                                                             |
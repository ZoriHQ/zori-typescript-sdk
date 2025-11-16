# TypesListPaymentProvidersResponse

## Example Usage

```typescript
import { TypesListPaymentProvidersResponse } from "zorihq/models";

let value: TypesListPaymentProvidersResponse = {
  providers: [
    {
      createdAt: "2024-01-15T10:30:00Z",
      id: "550e8400-e29b-41d4-a716-446655440000",
      isActive: true,
      lastSyncedAt: "2024-01-15T10:30:00Z",
      organizationId: "770e8400-e29b-41d4-a716-446655440002",
      projectId: "660e8400-e29b-41d4-a716-446655440001",
      providerType: "stripe",
      updatedAt: "2024-01-15T10:30:00Z",
    },
  ],
  total: 3,
};
```

## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        | Example                                                                            |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `providers`                                                                        | [models.TypesPaymentProviderResponse](../models/typespaymentproviderresponse.md)[] | :heavy_minus_sign:                                                                 | N/A                                                                                |                                                                                    |
| `total`                                                                            | *number*                                                                           | :heavy_minus_sign:                                                                 | N/A                                                                                | 3                                                                                  |
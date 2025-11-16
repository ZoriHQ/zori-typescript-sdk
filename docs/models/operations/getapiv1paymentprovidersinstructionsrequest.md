# GetApiV1PaymentProvidersInstructionsRequest

## Example Usage

```typescript
import { GetApiV1PaymentProvidersInstructionsRequest } from "zorihq/models/operations";

let value: GetApiV1PaymentProvidersInstructionsRequest = {
  providerType: "paypal",
};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `providerType`                                                     | [operations.ProviderType](../../models/operations/providertype.md) | :heavy_check_mark:                                                 | Provider type                                                      |
| `projectId`                                                        | *string*                                                           | :heavy_minus_sign:                                                 | Project ID (required for Stripe Connect)                           |
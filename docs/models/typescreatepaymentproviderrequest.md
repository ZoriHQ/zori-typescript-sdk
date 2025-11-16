# TypesCreatePaymentProviderRequest

## Example Usage

```typescript
import { TypesCreatePaymentProviderRequest } from "zorihq/models";

let value: TypesCreatePaymentProviderRequest = {
  apiKey: "sk_test_xxxxx",
  projectId: "550e8400-e29b-41d4-a716-446655440000",
  providerType: "stripe",
  webhookSecret: "whsec_xxxxx",
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `apiKey`                                                                                                           | *string*                                                                                                           | :heavy_check_mark:                                                                                                 | N/A                                                                                                                | sk_test_xxxxx                                                                                                      |
| `projectId`                                                                                                        | *string*                                                                                                           | :heavy_check_mark:                                                                                                 | N/A                                                                                                                | 550e8400-e29b-41d4-a716-446655440000                                                                               |
| `providerType`                                                                                                     | [models.TypesCreatePaymentProviderRequestProviderType](../models/typescreatepaymentproviderrequestprovidertype.md) | :heavy_check_mark:                                                                                                 | N/A                                                                                                                | stripe                                                                                                             |
| `webhookSecret`                                                                                                    | *string*                                                                                                           | :heavy_check_mark:                                                                                                 | N/A                                                                                                                | whsec_xxxxx                                                                                                        |
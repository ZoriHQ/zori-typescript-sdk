# PutApiV1PaymentProvidersIdRequest

## Example Usage

```typescript
import { PutApiV1PaymentProvidersIdRequest } from "zorihq/models/operations";

let value: PutApiV1PaymentProvidersIdRequest = {
  id: "<id>",
  body: {
    apiKey: "sk_test_xxxxx",
    isActive: true,
    webhookSecret: "whsec_xxxxx",
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | Provider ID                                                                                   |
| `body`                                                                                        | [models.TypesUpdatePaymentProviderRequest](../../models/typesupdatepaymentproviderrequest.md) | :heavy_check_mark:                                                                            | Update details                                                                                |
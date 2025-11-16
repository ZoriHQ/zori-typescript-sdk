# GetApiV1PaymentProvidersStripeAppCallbackRequest

## Example Usage

```typescript
import { GetApiV1PaymentProvidersStripeAppCallbackRequest } from "zorihq/models/operations";

let value: GetApiV1PaymentProvidersStripeAppCallbackRequest = {
  code: "<value>",
  state: "Nevada",
};
```

## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `code`                              | *string*                            | :heavy_check_mark:                  | Authorization code                  |
| `state`                             | *string*                            | :heavy_check_mark:                  | State parameter for CSRF protection |
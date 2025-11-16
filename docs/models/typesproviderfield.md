# TypesProviderField

## Example Usage

```typescript
import { TypesProviderField } from "zorihq/models";

let value: TypesProviderField = {
  helpText: "Your Stripe secret key",
  label: "API Key",
  name: "api_key",
  placeholder: "sk_live_xxxxx",
  required: true,
  type: "password",
};
```

## Fields

| Field                  | Type                   | Required               | Description            | Example                |
| ---------------------- | ---------------------- | ---------------------- | ---------------------- | ---------------------- |
| `helpText`             | *string*               | :heavy_minus_sign:     | N/A                    | Your Stripe secret key |
| `label`                | *string*               | :heavy_minus_sign:     | N/A                    | API Key                |
| `name`                 | *string*               | :heavy_minus_sign:     | N/A                    | api_key                |
| `placeholder`          | *string*               | :heavy_minus_sign:     | N/A                    | sk_live_xxxxx          |
| `required`             | *boolean*              | :heavy_minus_sign:     | N/A                    | true                   |
| `type`                 | *string*               | :heavy_minus_sign:     | N/A                    | password               |
# TypesProviderInstructionsResponse

## Example Usage

```typescript
import { TypesProviderInstructionsResponse } from "zorihq/models";

let value: TypesProviderInstructionsResponse = {
  connectionMethod: "oauth",
  fields: [
    {
      helpText: "Your Stripe secret key",
      label: "API Key",
      name: "api_key",
      placeholder: "sk_live_xxxxx",
      required: true,
      type: "password",
    },
  ],
  instructions: "Click the button below to connect your Stripe account",
  oauthUrl: "https://connect.stripe.com/oauth/authorize?...",
  providerType: "stripe",
};
```

## Fields

| Field                                                                                                              | Type                                                                                                               | Required                                                                                                           | Description                                                                                                        | Example                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| `connectionMethod`                                                                                                 | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                | oauth                                                                                                              |
| `fields`                                                                                                           | [models.TypesProviderField](../models/typesproviderfield.md)[]                                                     | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                |                                                                                                                    |
| `instructions`                                                                                                     | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                | Click the button below to connect your Stripe account                                                              |
| `oauthUrl`                                                                                                         | *string*                                                                                                           | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                | https://connect.stripe.com/oauth/authorize?...                                                                     |
| `providerType`                                                                                                     | [models.TypesProviderInstructionsResponseProviderType](../models/typesproviderinstructionsresponseprovidertype.md) | :heavy_minus_sign:                                                                                                 | N/A                                                                                                                | stripe                                                                                                             |
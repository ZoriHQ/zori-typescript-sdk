<!-- Start SDK Example Usage [usage] -->
```typescript
import { ZoriHq } from "zorihq";

const zoriHq = new ZoriHq({
  serverURL: "https://api.example.com",
  apiKeyAuth: process.env["ZORIHQ_API_KEY_AUTH"] ?? "",
});

async function run() {
  const result = await zoriHq.analytics.getApiV1AnalyticsEventsFilterOptions({
    customerId: "cus_xyz789",
    projectId: "proj_123",
    referrer: "https://google.com",
    utmtag: "utm_source",
    utmtagValue: "google",
    visitorId: "visitor_abc123",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->
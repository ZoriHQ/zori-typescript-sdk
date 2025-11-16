# ServicesListProjectsResponse

## Example Usage

```typescript
import { ServicesListProjectsResponse } from "zorihq/models";

let value: ServicesListProjectsResponse = {
  projects: [
    {
      allowLocalHost: false,
      createdAt: "2024-01-15T10:30:00Z",
      domain: "https://example.com",
      firstEventReceivedAt: "2024-01-15T10:30:00Z",
      id: "550e8400-e29b-41d4-a716-446655440000",
      name: "My Awesome Project",
      organizationId: "660e8400-e29b-41d4-a716-446655440001",
      projectToken: "zori_pt_1234567890",
      updatedAt: "2024-01-15T10:30:00Z",
    },
  ],
  total: 10,
};
```

## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          | Example                                              |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `projects`                                           | [models.ModelsProject](../models/modelsproject.md)[] | :heavy_minus_sign:                                   | N/A                                                  |                                                      |
| `total`                                              | *number*                                             | :heavy_minus_sign:                                   | N/A                                                  | 10                                                   |
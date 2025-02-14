[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/types](../wiki/features.Technician.types) / TechnicianInfo

# Type Alias: TechnicianInfo

> **TechnicianInfo**: `Pick`\<[`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType), `"id"` \| `"name"`\>

Defined in: [src/features/Technician/types.ts:157](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/types.ts#L157)

Represents a subset of information about a technician.

This type is created by picking specific properties ('id' and 'name')
from the `TechnicianType` type. It can be used in cases where
only a limited amount of data about a technician is required.

Properties:
- id: The unique identifier for the technician.
- name: The name of the technician.

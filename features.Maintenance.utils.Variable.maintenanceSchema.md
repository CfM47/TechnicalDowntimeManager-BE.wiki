[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/utils](../wiki/features.Maintenance.utils) / maintenanceSchema

# Variable: maintenanceSchema

> `const` **maintenanceSchema**: `ZodObject`\<\{ `cost`: `ZodNumber`; `id_equipment`: `ZodString`; `id_technician`: `ZodString`; `type`: `ZodEnum`\<\[`string`, `...string[]`\]\>; \}, `"strip"`, `ZodTypeAny`, \{ `cost`: `number`; `id_equipment`: `string`; `id_technician`: `string`; `type`: `string`; \}, \{ `cost`: `number`; `id_equipment`: `string`; `id_technician`: `string`; `type`: `string`; \}\>

Defined in: [src/features/Maintenance/utils.ts:28](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/utils.ts#L28)

Represents the schema for the maintenance data structure.

This schema defines the properties required for a maintenance record and enforces validation rules
to ensure data integrity.

Properties:
- `id_technician`: A string representing the unique identifier of the technician performing the maintenance. Must be a valid UUID.
- `id_equipment`: A string representing the unique identifier of the equipment being maintained. Must be a valid UUID.
- `type`: The type of maintenance being performed. This is validated against the predefined values in the `maintenanceType`.
- `cost`: A positive number representing the cost associated with the maintenance task.

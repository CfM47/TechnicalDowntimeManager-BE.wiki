[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/schema](../wiki/features.Maintenance.schema) / NewMaintenance

# Type Alias: NewMaintenance

> **NewMaintenance**: *typeof* `maintenance.$inferInsert`

Defined in: [src/features/Maintenance/schema.ts:72](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/schema.ts#L72)

Represents the structure for a new maintenance record insertion.

This type is derived from the inferred insert type of the `maintenance` object,
providing the expected shape and fields for creating a new entry in the maintenance system.

Typically used when defining the data input for adding maintenance records to ensure
type safety and consistency with the database schema.

[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/schema](../wiki/features.Technician.schema) / Technician

# Type Alias: Technician

> **Technician**: *typeof* `technician.$inferSelect`

Defined in: [src/features/Technician/schema.ts:36](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/schema.ts#L36)

Represents a Technician type, inferred from the database model using the `$inferSelect` method.

This type reflects the shape of data selected from the database for a Technician entity.
It is designed to provide type safety and ensure consistent use of Technician-related data
when working with the application.

The `$inferSelect` utility is used to generate this type dynamically based on the schema
definition provided in the database layer, ensuring that the type matches the database structure.

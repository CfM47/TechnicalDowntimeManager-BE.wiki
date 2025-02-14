[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/schema](../wiki/features.Transfer.schema) / NewTransfer

# Type Alias: NewTransfer

> **NewTransfer**: *typeof* `transfer.$inferInsert`

Defined in: [src/features/Transfer/schema.ts:93](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/schema.ts#L93)

Represents a new transfer based on the inferred insert type from the transfer schema.

This type is derived from the transfer schema to ensure the structure
matches the expected input for creating or inserting transfer records.

Use this type to validate or enforce the shape of data being passed
to operations or functions that handle new transfer creation.

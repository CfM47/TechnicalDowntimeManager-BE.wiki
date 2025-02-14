[Technical Downtime Manager --Backend](../wiki/Home) / [features/Department/utils](../wiki/features.Department.utils) / departmentSchema

# Variable: departmentSchema

> `const` **departmentSchema**: `ZodObject`\<\{ `name`: `ZodString`; \}, `"strip"`, `ZodTypeAny`, \{ `name`: `string`; \}, \{ `name`: `string`; \}\>

Defined in: [src/features/Department/utils.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/utils.ts#L12)

Represents the schema definition for a department entity.

This schema uses `zod` to validate the structure of a department object.
It ensures that the department object contains the required fields and adheres
to the specified types.

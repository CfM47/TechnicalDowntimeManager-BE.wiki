[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/utils](../wiki/features.Technician.utils) / technicianSchema

# Variable: technicianSchema

> `const` **technicianSchema**: `ZodObject`\<\{ `exp_years`: `ZodNumber`; `id_user`: `ZodString`; `specialty`: `ZodString`; \}, `"strip"`, `ZodTypeAny`, \{ `exp_years`: `number`; `id_user`: `string`; `specialty`: `string`; \}, \{ `exp_years`: `number`; `id_user`: `string`; `specialty`: `string`; \}\>

Defined in: [src/features/Technician/utils.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/utils.ts#L22)

Represents the schema for a technician entity.

This schema is used to validate the structure of a technician object.
It defines the required fields and their respective data types. The object includes:
- `id_user`: A UUID string that uniquely identifies the technician.
- `exp_years`: A positive integer representing the number of years of experience.
- `specialty`: A string indicating the area of specialty of the technician.

This schema ensures the technician data adheres to the required structure and validations.

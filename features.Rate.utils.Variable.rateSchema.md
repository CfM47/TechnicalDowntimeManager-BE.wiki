[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/utils](../wiki/features.Rate.utils) / rateSchema

# Variable: rateSchema

> `const` **rateSchema**: `ZodObject`\<\{ `comment`: `ZodString`; `id_technician`: `ZodString`; `id_user`: `ZodString`; `score`: `ZodNumber`; \}, `"strip"`, `ZodTypeAny`, \{ `comment`: `string`; `id_technician`: `string`; `id_user`: `string`; `score`: `number`; \}, \{ `comment`: `string`; `id_technician`: `string`; `id_user`: `string`; `score`: `number`; \}\>

Defined in: [src/features/Rate/utils.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/utils.ts#L15)

rateSchema is a schema definition used for validating rating information.
It ensures that the necessary data fields meet specific requirements for structure and value.

Properties:
- id_technician: A unique identifier for the technician, represented as a valid UUID string.
- id_user: A unique identifier for the user providing the rating, represented as a valid UUID string.
- comment: A textual comment or feedback associated with the rating.
- score: A numerical score rating, constrained to be between 1 and 5 inclusive.

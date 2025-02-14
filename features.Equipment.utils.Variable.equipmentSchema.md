[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/utils](../wiki/features.Equipment.utils) / equipmentSchema

# Variable: equipmentSchema

> `const` **equipmentSchema**: `ZodObject`\<\{ `id_department`: `ZodString`; `name`: `ZodString`; `status`: `ZodEnum`\<\[`string`, `...string[]`\]\>; `type`: `ZodEnum`\<\[`string`, `...string[]`\]\>; \}, `"strip"`, `ZodTypeAny`, \{ `id_department`: `string`; `name`: `string`; `status`: `string`; `type`: `string`; \}, \{ `id_department`: `string`; `name`: `string`; `status`: `string`; `type`: `string`; \}\>

Defined in: [src/features/Equipment/utils.ts:37](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/utils.ts#L37)

Schema definition for equipment data.

The `equipmentSchema` object defines the structure and validation rules for equipment-related information.

Properties:
- `name`: A required string field that specifies the name of the equipment, limited to a maximum of 255 characters.
- `type`: Custom property representing the category or type of the equipment, based on the predefined `equipmentType`.
- `status`: Custom property representing the operational status of the equipment, adhering to the predefined `equipmentState`.
- `id_department`: A required UUID string that identifies the department associated with the equipment.

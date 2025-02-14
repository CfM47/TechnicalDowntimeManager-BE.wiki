[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/utils](../wiki/features.Downtime.utils) / downtimeSchema

# Variable: downtimeSchema

> `const` **downtimeSchema**: `ZodObject`\<\{ `cause`: `ZodString`; `id_dep_receiver`: `ZodString`; `id_equipment`: `ZodString`; `id_receiver`: `ZodString`; `id_sender`: `ZodString`; `status`: `ZodEnum`\<\[`string`, `...string[]`\]\>; \}, `"strip"`, `ZodTypeAny`, \{ `cause`: `string`; `id_dep_receiver`: `string`; `id_equipment`: `string`; `id_receiver`: `string`; `id_sender`: `string`; `status`: `string`; \}, \{ `cause`: `string`; `id_dep_receiver`: `string`; `id_equipment`: `string`; `id_receiver`: `string`; `id_sender`: `string`; `status`: `string`; \}\>

Defined in: [src/features/Downtime/utils.ts:35](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/utils.ts#L35)

Downtime schema definition.

Represents the data structure for downtime records.

Properties:
- id_sender: A UUID string representing the sender's unique identifier.
- id_receiver: A UUID string representing the receiver's unique identifier.
- id_equipment: A UUID string representing the equipment's unique identifier.
- id_dep_receiver: A UUID string representing the department or receiver's unique identifier.
- status: The current status of the downtime, represented as `downtimeStatus`.
- cause: A string providing the reason or cause of the downtime.

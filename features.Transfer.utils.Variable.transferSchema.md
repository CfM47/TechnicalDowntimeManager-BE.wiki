[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/utils](../wiki/features.Transfer.utils) / transferSchema

# Variable: transferSchema

> `const` **transferSchema**: `ZodObject`\<\{ `id_equipment`: `ZodString`; `id_receiver`: `ZodString`; `id_receiver_dep`: `ZodString`; `id_sender`: `ZodString`; `status`: `ZodEnum`\<\[`string`, `...string[]`\]\>; \}, `"strip"`, `ZodTypeAny`, \{ `id_equipment`: `string`; `id_receiver`: `string`; `id_receiver_dep`: `string`; `id_sender`: `string`; `status`: `string`; \}, \{ `id_equipment`: `string`; `id_receiver`: `string`; `id_receiver_dep`: `string`; `id_sender`: `string`; `status`: `string`; \}\>

Defined in: [src/features/Transfer/utils.ts:39](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/utils.ts#L39)

Schema definition for a transfer object.

This schema is used to validate the data structure for transfers involving a sender,
receiver, equipment, receiver department, and the transfer status. Each field is expected
to meet specific validation requirements.

Fields:
- id_sender: Represents the unique identifier for the sender. Must be a valid UUID.
- id_receiver: Represents the unique identifier for the receiver. Must be a valid UUID.
- id_equipment: Represents the unique identifier for the equipment being transferred. Must be a valid UUID.
- id_receiver_dep: Represents the unique identifier for the receiver's department. Must be a valid UUID.
- status: Represents the current status of the transfer. Refers to the predefined transferStatus schema.

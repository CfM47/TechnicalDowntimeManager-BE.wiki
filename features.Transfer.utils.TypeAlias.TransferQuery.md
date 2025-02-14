[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/utils](../wiki/features.Transfer.utils) / TransferQuery

# Type Alias: TransferQuery

> **TransferQuery**: `object`

Defined in: [src/features/Transfer/utils.ts:61](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/utils.ts#L61)

Represents a transfer query with optional parameters for filtering or specifying transfer details.

This type is used to define the structure of a transfer query object.

Properties:
- `id_sender` (string, optional): The unique identifier of the sender.
- `id_receiver` (string, optional): The unique identifier of the receiver.
- `id_equipment` (string, optional): The unique identifier of the equipment being transferred.
- `date` (string, optional): The date of the transfer in a specific format (e.g., ISO 8601).
- `id_origin_dep` (string, optional): The unique identifier of the originating department.
- `id_receiver_dep` (string, optional): The unique identifier of the receiving department.
- `status` (string, optional): The status of the transfer (e.g., pending, completed, etc.).

## Type declaration

### date?

> `optional` **date**: `string`

### id\_equipment?

> `optional` **id\_equipment**: `string`

### id\_origin\_dep?

> `optional` **id\_origin\_dep**: `string`

### id\_receiver?

> `optional` **id\_receiver**: `string`

### id\_receiver\_dep?

> `optional` **id\_receiver\_dep**: `string`

### id\_sender?

> `optional` **id\_sender**: `string`

### status?

> `optional` **status**: `string`

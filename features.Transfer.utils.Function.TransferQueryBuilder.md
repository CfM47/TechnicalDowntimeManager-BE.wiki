[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/utils](../wiki/features.Transfer.utils) / TransferQueryBuilder

# Function: TransferQueryBuilder()

> **TransferQueryBuilder**(`query`): `SQL`\<`unknown`\>[]

Defined in: [src/features/Transfer/utils.ts:87](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/utils.ts#L87)

Builds a query for filtering transfer records based on the provided criteria.

## Parameters

### query

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

An object containing the filtering criteria for the transfer query.
The available properties in the query object include:
  - `id_sender`: The ID of the sender.
  - `id_receiver`: The ID of the receiver.
  - `id_equipment`: The ID of the equipment being transferred.
  - `date`: The date of the transfer.
  - `id_origin_dep`: The ID of the originating department.
  - `id_receiver_dep`: The ID of the receiving department.
  - `status`: The status of the transfer.
Only properties present in the query object will be used to generate filters.

## Returns

`SQL`\<`unknown`\>[]

An array of SQL filter conditions based on the given query parameters.

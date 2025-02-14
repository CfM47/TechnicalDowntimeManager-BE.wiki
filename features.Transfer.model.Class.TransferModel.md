[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/model](../wiki/features.Transfer.model) / TransferModel

# Class: TransferModel

Defined in: [src/features/Transfer/model.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/model.ts#L25)

Class representing the Transfer model.
This class implements the ITransferModel interface and provides methods
for creating, retrieving, updating, and deleting transfer records in the database.

Methods:
- create(newTransfer: NewTransfer): Creates a new transfer record.
- delete(keys: TransferQuery): Deletes a transfer record by its keys.
- getAll(filter: TransferQuery): Retrieves all transfer records matching the filter.
- getById(keys: TransferQuery): Retrieves a transfer record by its keys.
- update(keys: TransferQuery, transferData: Partial<Transfer>): Updates a transfer record by its keys.

## Implements

- [`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel)

## Constructors

### new TransferModel()

> **new TransferModel**(): [`TransferModel`](../wiki/features.Transfer.model.Class.TransferModel)

#### Returns

[`TransferModel`](../wiki/features.Transfer.model.Class.TransferModel)

## Methods

### create()

> **create**(`newTransfer`): `Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

Defined in: [src/features/Transfer/model.ts:32](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/model.ts#L32)

Creates a new transfer record in the database and retrieves the created transfer.

#### Parameters

##### newTransfer

The details of the new transfer to be created.

###### date?

`string`

###### id_equipment

`string`

###### id_origin_dep

`string`

###### id_receiver

`string`

###### id_receiver_dep

`string`

###### id_sender

`string`

###### status

`string`

#### Returns

`Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

A promise that resolves to the created transfer object, or null if not found.

#### Implementation of

[`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel).[`create`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/Transfer/model.ts:51](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/model.ts#L51)

Deletes records from the 'transfer' table that match the provided query filters.

#### Parameters

##### keys

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

An object containing query filters to identify the records to delete.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the deletion is complete.

#### Implementation of

[`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel).[`delete`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>\>

Defined in: [src/features/Transfer/model.ts:63](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/model.ts#L63)

Retrieves a list of transfers based on the specified filter and pagination criteria.

#### Parameters

##### filter

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

The query object containing filtering conditions for transfers.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

The pagination object specifying the page number and size.

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>\>

A promise that resolves to a paginated response containing transfer items, pagination details, and the total count.

#### Implementation of

[`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel).[`getAll`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

Defined in: [src/features/Transfer/model.ts:100](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/model.ts#L100)

Retrieves a transfer record by the specified query keys.

#### Parameters

##### keys

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

The query parameters used to filter the transfer records.

#### Returns

`Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

Returns a promise that resolves to the transfer record if found, or null if no record matches the criteria.

#### Implementation of

[`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel).[`getById`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel#getbyid)

***

### update()

> **update**(`keys`, `transferData`): `Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

Defined in: [src/features/Transfer/model.ts:128](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/model.ts#L128)

Updates the transfer record in the database based on the provided query parameters and data.

#### Parameters

##### keys

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

Query parameters to identify the transfer record to update.

##### transferData

`Partial`\<\{ `date`: `string`; `id_equipment`: `string`; `id_origin_dep`: `string`; `id_receiver`: `string`; `id_receiver_dep`: `string`; `id_sender`: `string`; `status`: `string`; \}\>

Partial transfer data to update the identified record.

#### Returns

`Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

A promise that resolves to the updated transfer object or null if not found.

#### Implementation of

[`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel).[`update`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel#update)

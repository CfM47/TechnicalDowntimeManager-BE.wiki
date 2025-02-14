[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/ITransferModel](../wiki/Interfaces.ITransferModel) / ITransferModel

# Interface: ITransferModel

Defined in: [src/Interfaces/ITransferModel.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/ITransferModel.ts#L20)

Interface representing a transfer model.

This interface extends the IRepository interface with specific type parameters
for handling transfer-related operations. It is designed to provide the abstraction
necessary for managing transfer data and its interaction with the underlying system or database.

## Template

Represents the type for querying transfers.

## Template

Represents the type for creating a new transfer.

## Template

Represents the transfer entity.

## Template

Represents any specific type or category related to transfers.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery), [`NewTransfer`](../wiki/features.Transfer.schema.TypeAlias.NewTransfer), [`Transfer`](../wiki/features.Transfer.schema.TypeAlias.Transfer), [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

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

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

#### Returns

`Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`TransferQuery`](../wiki/features.Transfer.utils.TypeAlias.TransferQuery)

##### rateData

`Partial`\<\{ `date`: `string`; `id_equipment`: `string`; `id_origin_dep`: `string`; `id_receiver`: `string`; `id_receiver_dep`: `string`; `id_sender`: `string`; `status`: `string`; \}\>

#### Returns

`Promise`\<`null` \| [`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

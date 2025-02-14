[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/IDowntimeModel](../wiki/Interfaces.IDowntimeModel) / IDowntimeModel

# Interface: IDowntimeModel

Defined in: [src/Interfaces/IDowntimeModel.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IDowntimeModel.ts#L19)

Interface representing a model for handling downtime-related data operations.
Extends the capabilities of the generic IRepository with additional methods specific to downtime management.

## Template

The type representing the structure of downtime query parameters.

## Template

The type representing the structure of a new downtime record.

## Template

The type representing the structure of an existing downtime record.

## Template

The type representing the detailed structure or category of downtime information.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery), [`NewDowntime`](../wiki/features.Downtime.schema.TypeAlias.NewDowntime), [`Downtime`](../wiki/features.Downtime.schema.TypeAlias.Downtime), [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

###### cause

`string`

###### date?

`string`

###### id_dep_receiver

`string`

###### id_equipment

`string`

###### id_receiver

`string`

###### id_sender

`string`

###### status

`string`

#### Returns

`Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

#### Returns

`Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### getLastYearDowntime()

> **getLastYearDowntime**(`pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

Defined in: [src/Interfaces/IDowntimeModel.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IDowntimeModel.ts#L21)

#### Parameters

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

##### rateData

`Partial`\<\{ `cause`: `string`; `date`: `string`; `id_dep_receiver`: `string`; `id_equipment`: `string`; `id_receiver`: `string`; `id_sender`: `string`; `status`: `string`; \}\>

#### Returns

`Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

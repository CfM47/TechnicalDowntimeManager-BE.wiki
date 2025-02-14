[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/model](../wiki/features.Downtime.model) / DowntimeModel

# Class: DowntimeModel

Defined in: [src/features/Downtime/model.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/model.ts#L18)

DowntimeModel is a service class responsible for handling operations related to downtime records.
It provides methods to create, retrieve, update, delete, and query downtime records
from a persistent data source with optional filtering and pagination.

## Implements

- [`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel)

## Constructors

### new DowntimeModel()

> **new DowntimeModel**(): [`DowntimeModel`](../wiki/features.Downtime.model.Class.DowntimeModel)

#### Returns

[`DowntimeModel`](../wiki/features.Downtime.model.Class.DowntimeModel)

## Methods

### create()

> **create**(`newDowntime`): `Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

Defined in: [src/features/Downtime/model.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/model.ts#L25)

Creates a new downtime record.

#### Parameters

##### newDowntime

The new downtime data to be created.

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

The created downtime record or null if creation failed.

#### Implementation of

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel).[`create`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/Downtime/model.ts:42](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/model.ts#L42)

Deletes a downtime record based on the provided keys.

#### Parameters

##### keys

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

The composite key to identify the downtime record to be deleted.

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel).[`delete`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

Defined in: [src/features/Downtime/model.ts:54](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/model.ts#L54)

Retrieves all downtime records based on the provided filter.

#### Parameters

##### filter

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

The filter criteria to retrieve downtime records.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

An array of downtime records matching the filter criteria.

#### Implementation of

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel).[`getAll`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

Defined in: [src/features/Downtime/model.ts:84](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/model.ts#L84)

Retrieves a downtime record by its composite key.

#### Parameters

##### keys

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

The composite key to identify the downtime record.

#### Returns

`Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

The downtime record matching the composite key or null if not found.

#### Implementation of

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel).[`getById`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel#getbyid)

***

### getLastYearDowntime()

> **getLastYearDowntime**(`pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

Defined in: [src/features/Downtime/model.ts:129](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/model.ts#L129)

Retrieves downtime records for the last year with pagination.

#### Parameters

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

The pagination information to limit the number of records.

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>\>

An array of downtime records from the last year.

#### Throws

Will throw an error if the database query fails.

#### Implementation of

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel).[`getLastYearDowntime`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel#getlastyeardowntime)

***

### update()

> **update**(`keys`, `downtimeData`): `Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

Defined in: [src/features/Downtime/model.ts:105](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/model.ts#L105)

Updates a downtime record by its composite key.

#### Parameters

##### keys

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

The composite key to identify the downtime record to be updated.

##### downtimeData

`Partial`\<\{ `cause`: `string`; `date`: `string`; `id_dep_receiver`: `string`; `id_equipment`: `string`; `id_receiver`: `string`; `id_sender`: `string`; `status`: `string`; \}\>

The partial downtime data to update.

#### Returns

`Promise`\<`null` \| [`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)\>

The updated downtime record or null if update failed.

#### Implementation of

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel).[`update`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel#update)

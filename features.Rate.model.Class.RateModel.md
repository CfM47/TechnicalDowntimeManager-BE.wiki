[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/model](../wiki/features.Rate.model) / RateModel

# Class: RateModel

Defined in: [src/features/Rate/model.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/model.ts#L17)

The `RateModel` class provides methods for interacting with rate data in the database.
It includes functionality to create, retrieve, update, and delete rates, as well as to fetch multiple rates with filtering, pagination, and sorting options.

Implements the `IRateModel` interface.

## Implements

- [`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel)

## Constructors

### new RateModel()

> **new RateModel**(): [`RateModel`](../wiki/features.Rate.model.Class.RateModel)

#### Returns

[`RateModel`](../wiki/features.Rate.model.Class.RateModel)

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

Defined in: [src/features/Rate/model.ts:107](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/model.ts#L107)

Creates a new rate.

#### Parameters

##### newRate

The data for the new rate.

###### comment

`string`

###### date?

`string`

###### id_technician

`string`

###### id_user

`string`

###### score

`number`

#### Returns

`Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

A promise that resolves to the created rate if successful, otherwise null.

#### Implementation of

[`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel).[`create`](../wiki/Interfaces.IRateModel.Interface.IRateModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/Rate/model.ts:64](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/model.ts#L64)

Deletes a rate by its ID.

#### Parameters

##### keys

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

The query parameters to identify the rate.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the rate is deleted.

#### Implementation of

[`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel).[`delete`](../wiki/Interfaces.IRateModel.Interface.IRateModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`RateType`](../wiki/features.Rate.types.Interface.RateType)\>\>

Defined in: [src/features/Rate/model.ts:77](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/model.ts#L77)

Retrieves all rates based on the provided filter.

#### Parameters

##### filter

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

The query parameters to filter the rates.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`RateType`](../wiki/features.Rate.types.Interface.RateType)\>\>

A promise that resolves to an array of rates.

#### Implementation of

[`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel).[`getAll`](../wiki/Interfaces.IRateModel.Interface.IRateModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

Defined in: [src/features/Rate/model.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/model.ts#L24)

Retrieves a rate by its ID.

#### Parameters

##### keys

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

The query parameters to identify the rate.

#### Returns

`Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

A promise that resolves to the rate if found, otherwise null.

#### Implementation of

[`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel).[`getById`](../wiki/Interfaces.IRateModel.Interface.IRateModel#getbyid)

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

Defined in: [src/features/Rate/model.ts:43](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/model.ts#L43)

Updates a rate by its ID.

#### Parameters

##### keys

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

The query parameters to identify the rate.

##### rateData

`Partial`\<\{ `comment`: `string`; `date`: `string`; `id_technician`: `string`; `id_user`: `string`; `score`: `number`; \}\>

The data to update the rate with.

#### Returns

`Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

A promise that resolves to the updated rate if successful, otherwise null.

#### Implementation of

[`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel).[`update`](../wiki/Interfaces.IRateModel.Interface.IRateModel#update)

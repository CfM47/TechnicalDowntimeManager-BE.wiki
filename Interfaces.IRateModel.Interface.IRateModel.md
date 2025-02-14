[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/IRateModel](../wiki/Interfaces.IRateModel) / IRateModel

# Interface: IRateModel

Defined in: [src/Interfaces/IRateModel.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRateModel.ts#L22)

Interface representing a rate model.

IRateModel extends the generic IRepository interface, which defines the core
repository operations specific to rate models. The type parameters for
IRepository used in the declaration are:
- RateQuery: The object type for querying rates.
- NewRate: The object type for creating a new rate.
- Rate: The type representing a rate entity.
- RateType: The type representing different types/categories of rates.

Implementations of this interface typically handle operations such as
fetching, creating, updating, or deleting rate entities, while adhering to
the structure and constraints defined by the IRepository interface.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery), [`NewRate`](../wiki/features.Rate.schema.TypeAlias.NewRate), [`Rate`](../wiki/features.Rate.schema.TypeAlias.Rate), [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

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

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`RateType`](../wiki/features.Rate.types.Interface.RateType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`RateType`](../wiki/features.Rate.types.Interface.RateType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

#### Returns

`Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

##### rateData

`Partial`\<\{ `comment`: `string`; `date`: `string`; `id_technician`: `string`; `id_user`: `string`; `score`: `number`; \}\>

#### Returns

`Promise`\<`null` \| [`RateType`](../wiki/features.Rate.types.Interface.RateType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

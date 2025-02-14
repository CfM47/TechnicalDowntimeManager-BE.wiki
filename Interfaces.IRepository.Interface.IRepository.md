[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/IRepository](../wiki/Interfaces.IRepository) / IRepository

# Interface: IRepository\<TQuery, TNew, TInsert, T\>

Defined in: [src/Interfaces/IRepository.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L12)

IRepository interface defines a generic contract for CRUD operations on a data repository.

## Extended by

- [`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)
- [`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel)
- [`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)
- [`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel)
- [`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel)
- [`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)
- [`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel)
- [`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

## Type Parameters

• **TQuery**

The type defining the query/filter parameters used for fetching records.

• **TNew**

The type representing the structure of the data for creating a new record.

• **TInsert**

The type for partial or complete updates to an existing record.

• **T**

The type of the resulting record returned from repository operations.

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| `T`\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

`TNew`

#### Returns

`Promise`\<`null` \| `T`\>

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

`TQuery`

#### Returns

`Promise`\<`void`\>

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<`T`\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

`TQuery`

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<`T`\>\>

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| `T`\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

`TQuery`

#### Returns

`Promise`\<`null` \| `T`\>

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| `T`\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

`TQuery`

##### rateData

`Partial`\<`TInsert`\>

#### Returns

`Promise`\<`null` \| `T`\>

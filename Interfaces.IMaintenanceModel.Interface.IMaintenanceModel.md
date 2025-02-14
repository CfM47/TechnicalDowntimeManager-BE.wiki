[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/IMaintenanceModel](../wiki/Interfaces.IMaintenanceModel) / IMaintenanceModel

# Interface: IMaintenanceModel

Defined in: [src/Interfaces/IMaintenanceModel.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IMaintenanceModel.ts#L17)

IMaintenanceModel is an interface that extends IRepository with specific type parameters.
This interface represents the contract for managing and performing operations related to maintenance data.

Type Parameters:
- MaintenanceQuery: Defines the type for querying maintenance data.
- NewMaintenance: Represents the type for creating new maintenance records.
- Maintenance: Represents the type for returned or existing maintenance records.
- MaintenanceType: Represents the type categorization or classification of maintenance.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery), [`NewMaintenance`](../wiki/features.Maintenance.schema.TypeAlias.NewMaintenance), [`Maintenance`](../wiki/features.Maintenance.schema.TypeAlias.Maintenance), [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

###### cost

`number`

###### date?

`string`

###### id_equipment

`string`

###### id_technician

`string`

###### type

`string`

#### Returns

`Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

#### Returns

`Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

##### rateData

`Partial`\<\{ `cost`: `number`; `date`: `string`; `id_equipment`: `string`; `id_technician`: `string`; `type`: `string`; \}\>

#### Returns

`Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

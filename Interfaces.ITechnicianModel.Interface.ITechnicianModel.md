[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/ITechnicianModel](../wiki/Interfaces.ITechnicianModel) / ITechnicianModel

# Interface: ITechnicianModel

Defined in: [src/Interfaces/ITechnicianModel.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/ITechnicianModel.ts#L15)

Represents the interface for the Technician model, extending the repository interface.
Provides methods to manage and retrieve technician-related data.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery), [`NewTechnician`](../wiki/features.Technician.schema.TypeAlias.NewTechnician), [`Technician`](../wiki/features.Technician.schema.TypeAlias.Technician), [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

###### exp_years

`number`

###### id_user

`string`

###### specialty

`string`

#### Returns

`Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

#### Returns

`Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### getInterventionData()

> **getInterventionData**(`technicianId`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianInterventionType`](../wiki/features.Technician.types.TypeAlias.TechnicianInterventionType)\>\>

Defined in: [src/Interfaces/ITechnicianModel.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/ITechnicianModel.ts#L20)

#### Parameters

##### technicianId

`string`

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianInterventionType`](../wiki/features.Technician.types.TypeAlias.TechnicianInterventionType)\>\>

***

### getTechniciansPerformance()

> **getTechniciansPerformance**(`pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianPerformanceType`](../wiki/features.Technician.types.Interface.TechnicianPerformanceType)\>\>

Defined in: [src/Interfaces/ITechnicianModel.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/ITechnicianModel.ts#L17)

#### Parameters

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianPerformanceType`](../wiki/features.Technician.types.Interface.TechnicianPerformanceType)\>\>

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

##### rateData

`Partial`\<\{ `exp_years`: `number`; `id_user`: `string`; `specialty`: `string`; \}\>

#### Returns

`Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

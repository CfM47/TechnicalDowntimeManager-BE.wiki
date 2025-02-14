[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/IEquipmentModel](../wiki/Interfaces.IEquipmentModel) / IEquipmentModel

# Interface: IEquipmentModel

Defined in: [src/Interfaces/IEquipmentModel.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IEquipmentModel.ts#L16)

The IEquipmentModel interface extends the generic IRepository interface,
providing operations specific to equipment entities within the application.
It includes methods for querying and managing equipment-related data,
along with additional functionalities tailored to equipment maintenance needs.

This interface includes a method to retrieve equipment with frequent maintenance issues
while supporting paginated responses for optimizing client requests and server efficiency.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery), [`NewEquipment`](../wiki/features.Equipment.schema.TypeAlias.NewEquipment), [`Equipment`](../wiki/features.Equipment.schema.TypeAlias.Equipment), [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

###### acquisition_date?

`string`

###### id?

`string`

###### id_department

`string`

###### name

`string`

###### status

`string`

###### type

`string`

#### Returns

`Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

#### Returns

`Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### getEquipmentsWithFrequentMaintenances()

> **getEquipmentsWithFrequentMaintenances**(`pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentWithMaintenances`](../wiki/features.Equipment.types.Interface.EquipmentWithMaintenances)\>\>

Defined in: [src/Interfaces/IEquipmentModel.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IEquipmentModel.ts#L18)

#### Parameters

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentWithMaintenances`](../wiki/features.Equipment.types.Interface.EquipmentWithMaintenances)\>\>

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

##### rateData

`Partial`\<\{ `acquisition_date`: `string`; `id`: `string`; `id_department`: `string`; `name`: `string`; `status`: `string`; `type`: `string`; \}\>

#### Returns

`Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

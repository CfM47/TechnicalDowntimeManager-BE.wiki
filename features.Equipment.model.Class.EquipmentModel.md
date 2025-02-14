[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/model](../wiki/features.Equipment.model) / EquipmentModel

# Class: EquipmentModel

Defined in: [src/features/Equipment/model.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/model.ts#L21)

Represents the equipment management model, providing methods to perform
CRUD operations and specific queries on equipment data.

## Implements

- [`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

## Constructors

### new EquipmentModel()

> **new EquipmentModel**(): [`EquipmentModel`](../wiki/features.Equipment.model.Class.EquipmentModel)

#### Returns

[`EquipmentModel`](../wiki/features.Equipment.model.Class.EquipmentModel)

## Methods

### create()

> **create**(`newEquipment`): `Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

Defined in: [src/features/Equipment/model.ts:30](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/model.ts#L30)

Creates a new equipment record.

Inserts a new equipment record into the database and returns the created record.

#### Parameters

##### newEquipment

The new equipment data to be inserted.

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

The created equipment record.

#### Implementation of

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel).[`create`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/model.ts:43](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/model.ts#L43)

Deletes an equipment record.

Removes the specified equipment record from the database.

#### Parameters

##### keys

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

The query keys to identify the equipment record to be deleted.

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel).[`delete`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>\>

Defined in: [src/features/Equipment/model.ts:58](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/model.ts#L58)

Retrieves all equipment records.

Fetches all equipment records from the database based on the provided filter.

#### Parameters

##### filter

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

The query filter to apply.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>\>

An array of equipment records.

#### Implementation of

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel).[`getAll`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

Defined in: [src/features/Equipment/model.ts:90](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/model.ts#L90)

Retrieves an equipment record by ID.

Fetches a single equipment record from the database based on the provided query keys.

#### Parameters

##### keys

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

The query keys to identify the equipment record.

#### Returns

`Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

The equipment record, or null if not found.

#### Implementation of

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel).[`getById`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel#getbyid)

***

### getEquipmentsWithFrequentMaintenances()

> **getEquipmentsWithFrequentMaintenances**(`pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentWithMaintenances`](../wiki/features.Equipment.types.Interface.EquipmentWithMaintenances)\>\>

Defined in: [src/features/Equipment/model.ts:124](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/model.ts#L124)

#### Parameters

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`EquipmentWithMaintenances`](../wiki/features.Equipment.types.Interface.EquipmentWithMaintenances)\>\>

#### Implementation of

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel).[`getEquipmentsWithFrequentMaintenances`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel#getequipmentswithfrequentmaintenances)

***

### update()

> **update**(`keys`, `equipmentData`): `Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

Defined in: [src/features/Equipment/model.ts:110](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/model.ts#L110)

Updates an equipment record.

Updates the specified equipment record in the database and returns the updated record.

#### Parameters

##### keys

[`EquipmentQuery`](../wiki/features.Equipment.utils.TypeAlias.EquipmentQuery)

The query keys to identify the equipment record to be updated.

##### equipmentData

`Partial`\<\{ `acquisition_date`: `string`; `id`: `string`; `id_department`: `string`; `name`: `string`; `status`: `string`; `type`: `string`; \}\>

The new data to update the equipment record with.

#### Returns

`Promise`\<`null` \| [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)\>

The updated equipment record, or null if not found.

#### Implementation of

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel).[`update`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel#update)

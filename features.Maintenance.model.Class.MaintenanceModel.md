[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/model](../wiki/features.Maintenance.model) / MaintenanceModel

# Class: MaintenanceModel

Defined in: [src/features/Maintenance/model.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/model.ts#L16)

The MaintenanceModel class provides methods for managing maintenance records, including creating,
retrieving, updating, and deleting records. It implements the IMaintenanceModel interface and interacts
with the database to perform these operations.

## Implements

- [`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel)

## Constructors

### new MaintenanceModel()

> **new MaintenanceModel**(): [`MaintenanceModel`](../wiki/features.Maintenance.model.Class.MaintenanceModel)

#### Returns

[`MaintenanceModel`](../wiki/features.Maintenance.model.Class.MaintenanceModel)

## Methods

### create()

> **create**(`newMaintenance`): `Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

Defined in: [src/features/Maintenance/model.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/model.ts#L23)

Creates a new maintenance record.

#### Parameters

##### newMaintenance

The data for the new maintenance record.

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

The created maintenance record or null if creation failed.

#### Implementation of

[`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel).[`create`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/Maintenance/model.ts:38](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/model.ts#L38)

Deletes a maintenance record.

#### Parameters

##### keys

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

The keys identifying the maintenance record to delete.

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel).[`delete`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>\>

Defined in: [src/features/Maintenance/model.ts:50](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/model.ts#L50)

Retrieves all maintenance records based on the provided filter.

#### Parameters

##### filter

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

The filter criteria for retrieving maintenance records.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

The pagination parameters for the query.*

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>\>

A list of maintenance records matching the filter criteria.

#### Implementation of

[`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel).[`getAll`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

Defined in: [src/features/Maintenance/model.ts:78](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/model.ts#L78)

Retrieves a maintenance record by its keys.

#### Parameters

##### keys

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

The keys identifying the maintenance record to retrieve.

#### Returns

`Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

The maintenance record matching the keys or null if not found.

#### Implementation of

[`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel).[`getById`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel#getbyid)

***

### update()

> **update**(`keys`, `maintenanceData`): `Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

Defined in: [src/features/Maintenance/model.ts:97](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/model.ts#L97)

Updates a maintenance record.

#### Parameters

##### keys

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

The keys identifying the maintenance record to update.

##### maintenanceData

`Partial`\<\{ `cost`: `number`; `date`: `string`; `id_equipment`: `string`; `id_technician`: `string`; `type`: `string`; \}\>

The data to update the maintenance record with.

#### Returns

`Promise`\<`null` \| [`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)\>

The updated maintenance record or null if update failed.

#### Implementation of

[`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel).[`update`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel#update)

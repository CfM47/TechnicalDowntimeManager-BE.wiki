[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/model](../wiki/features.Technician.model) / TechnicianModel

# Class: TechnicianModel

Defined in: [src/features/Technician/model.ts:31](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L31)

Represents the TechnicianModel class which provides various functionalities
to manage technicians including creation, deletion, retrieval, updates,
and accessing performance or intervention-related data.
Implements the ITechnicianModel interface.

## Implements

- [`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

## Constructors

### new TechnicianModel()

> **new TechnicianModel**(): [`TechnicianModel`](../wiki/features.Technician.model.Class.TechnicianModel)

#### Returns

[`TechnicianModel`](../wiki/features.Technician.model.Class.TechnicianModel)

## Methods

### create()

> **create**(`newTechnician`): `Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

Defined in: [src/features/Technician/model.ts:38](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L38)

Creates a new technician.

#### Parameters

##### newTechnician

The data for the new technician.

###### exp_years

`number`

###### id_user

`string`

###### specialty

`string`

#### Returns

`Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

The created technician or null if creation failed.

#### Implementation of

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel).[`create`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/Technician/model.ts:51](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L51)

Deletes a technician by query.

#### Parameters

##### keys

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

The query to identify the technician to delete.

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel).[`delete`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>\>

Defined in: [src/features/Technician/model.ts:63](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L63)

Retrieves all technicians based on a filter.

#### Parameters

##### filter

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

The filter to apply when retrieving technicians.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>\>

An array of technicians matching the filter.

#### Implementation of

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel).[`getAll`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

Defined in: [src/features/Technician/model.ts:91](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L91)

Retrieves a technician by query.

#### Parameters

##### keys

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

The query to identify the technician.

#### Returns

`Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

The technician matching the query or null if not found.

#### Implementation of

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel).[`getById`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel#getbyid)

***

### getInterventionData()

> **getInterventionData**(`technicianId`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianInterventionType`](../wiki/features.Technician.types.TypeAlias.TechnicianInterventionType)\>\>

Defined in: [src/features/Technician/model.ts:133](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L133)

Retrieves intervention data for a technician.

#### Parameters

##### technicianId

`string`

The ID of the technician.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

The pagination information.

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianInterventionType`](../wiki/features.Technician.types.TypeAlias.TechnicianInterventionType)\>\>

A paginated response containing the technician's intervention data.

#### Implementation of

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel).[`getInterventionData`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel#getinterventiondata)

***

### getTechniciansPerformance()

> **getTechniciansPerformance**(`pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianPerformanceType`](../wiki/features.Technician.types.Interface.TechnicianPerformanceType)\>\>

Defined in: [src/features/Technician/model.ts:196](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L196)

Retrieves the performance data of all technicians.

#### Parameters

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

The pagination information.

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`TechnicianPerformanceType`](../wiki/features.Technician.types.Interface.TechnicianPerformanceType)\>\>

A paginated response containing the performance data of technicians.

#### Implementation of

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel).[`getTechniciansPerformance`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel#gettechniciansperformance)

***

### update()

> **update**(`keys`, `technicianData`): `Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

Defined in: [src/features/Technician/model.ts:110](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/model.ts#L110)

Updates a technician by query.

#### Parameters

##### keys

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

The query to identify the technician to update.

##### technicianData

`Partial`\<\{ `exp_years`: `number`; `id_user`: `string`; `specialty`: `string`; \}\>

The data to update the technician with.

#### Returns

`Promise`\<`null` \| [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)\>

The updated technician or null if update failed.

#### Implementation of

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel).[`update`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel#update)

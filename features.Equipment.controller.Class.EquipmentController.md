[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/controller](../wiki/features.Equipment.controller) / EquipmentController

# Class: EquipmentController

Defined in: [src/features/Equipment/controller.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L20)

EquipmentController is responsible for handling operations related to managing
equipment records, such as creating, retrieving, updating, and deleting equipment,
as well as generating reports for equipment with frequent maintenances.

## Constructors

### new EquipmentController()

> **new EquipmentController**(`equipmentModel`, `departmentModel`): [`EquipmentController`](../wiki/features.Equipment.controller.Class.EquipmentController)

Defined in: [src/features/Equipment/controller.ts:30](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L30)

Constructs an EquipmentController.

#### Parameters

##### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

The model used to interact with the equipment database.

##### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

#### Returns

[`EquipmentController`](../wiki/features.Equipment.controller.Class.EquipmentController)

## Properties

### departmentModel

> **departmentModel**: [`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

Defined in: [src/features/Equipment/controller.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L22)

***

### equipmentModel

> **equipmentModel**: [`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

Defined in: [src/features/Equipment/controller.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L21)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/controller.ts:44](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L44)

Creates a new equipment record.

Validates the request body against the equipment schema and inserts the
new equipment record into the database.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

***

### delete()

> **delete**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/controller.ts:152](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L152)

Deletes an equipment record by ID.

Removes the specified equipment record from the database.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

***

### generateReportEquipmentWithFrequentMaintenances()

> **generateReportEquipmentWithFrequentMaintenances**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/controller.ts:180](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L180)

#### Parameters

##### req

`Request`

##### res

`Response`

#### Returns

`Promise`\<`void`\>

***

### getAll()

> **getAll**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/controller.ts:77](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L77)

Retrieves all equipment records.

Fetches all equipment records from the database based on the provided
query parameters.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

***

### getById()

> **getById**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/controller.ts:98](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L98)

Retrieves an equipment record by ID.

Fetches a single equipment record from the database based on the provided
equipment ID.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

***

### getEquipmentsWithFrequentMaintenances()

> **getEquipmentsWithFrequentMaintenances**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/controller.ts:168](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L168)

#### Parameters

##### req

`Request`

##### res

`Response`

#### Returns

`Promise`\<`void`\>

***

### update()

> **update**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Equipment/controller.ts:122](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/controller.ts#L122)

Updates an equipment record by ID.

Validates the request body against the equipment schema and updates the
specified equipment record in the database.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

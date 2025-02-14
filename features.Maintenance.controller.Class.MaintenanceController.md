[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/controller](../wiki/features.Maintenance.controller) / MaintenanceController

# Class: MaintenanceController

Defined in: [src/features/Maintenance/controller.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L19)

Controller responsible for managing maintenance-related operations.

## Constructors

### new MaintenanceController()

> **new MaintenanceController**(`maintenanceModel`, `technicianModel`, `equipmentModel`): [`MaintenanceController`](../wiki/features.Maintenance.controller.Class.MaintenanceController)

Defined in: [src/features/Maintenance/controller.ts:30](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L30)

Constructs a new `MaintenanceController`.

#### Parameters

##### maintenanceModel

[`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel)

The model used to interact with the maintenance data.

##### technicianModel

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

##### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

#### Returns

[`MaintenanceController`](../wiki/features.Maintenance.controller.Class.MaintenanceController)

## Properties

### equipmentModel

> **equipmentModel**: [`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

Defined in: [src/features/Maintenance/controller.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L22)

***

### maintenanceModel

> **maintenanceModel**: [`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel)

Defined in: [src/features/Maintenance/controller.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L20)

***

### technicianModel

> **technicianModel**: [`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

Defined in: [src/features/Maintenance/controller.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L21)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Maintenance/controller.ts:49](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L49)

Creates a new maintenance record.

Validates the request body against the `maintenanceSchema` and creates a new maintenance record
if the validation is successful. Responds with the created maintenance record or an error message.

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

Defined in: [src/features/Maintenance/controller.ts:182](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L182)

Deletes a maintenance record by ID.

Deletes a maintenance record based on the technician ID, equipment ID, and date provided in the request parameters.
Responds with a success message or an error message if not found.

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

### generateEquipmentHistory()

> **generateEquipmentHistory**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Maintenance/controller.ts:221](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L221)

Asynchronously generates a maintenance history report for equipment based on the provided filters and format, and sends the report as a downloadable file.

#### Parameters

##### req

`Request`

The HTTP request object, including query parameters for pagination, format, and filters.

##### res

`Response`

The HTTP response object used to send the generated report or error messages.

#### Returns

`Promise`\<`void`\>

#### Throws

If an error occurs during report generation or fetching data, a 500 status with an error message is returned.

Query Parameters:
- `page` (optional): Page number for paginated results.
- `size` (optional): Number of items per page for pagination.
- `format` (optional): Format of the report, defaults to 'pdf'.
- Additional filters for querying maintenance data can be passed as query parameters.

Response:
- Returns a downloadable report file in the specified format with a `200` status code if successful.
- Returns a `400` status with an error message if the format is not supported.
- Returns a `500` status with an error message if an unknown error occurs.

***

### getAll()

> **getAll**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Maintenance/controller.ts:91](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L91)

Retrieves all maintenance records.

Retrieves all maintenance records based on the provided query parameters.
Responds with the list of maintenance records or an error message.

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

Defined in: [src/features/Maintenance/controller.ts:112](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L112)

Retrieves a maintenance record by ID.

Retrieves a maintenance record based on the technician ID, equipment ID, and date provided in the request parameters.
Responds with the maintenance record or an error message if not found.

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

### update()

> **update**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Maintenance/controller.ts:142](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/controller.ts#L142)

Updates a maintenance record by ID.

Validates the request body against the `maintenanceSchema` and updates the maintenance record
if the validation is successful. Responds with the updated maintenance record or an error message.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

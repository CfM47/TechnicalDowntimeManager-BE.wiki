[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/controller](../wiki/features.Technician.controller) / TechnicianController

# Class: TechnicianController

Defined in: [src/features/Technician/controller.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L26)

TechnicianController manages HTTP requests related to technicians,
including creation, retrieval, update, deletion, and generation of reports.

## Constructors

### new TechnicianController()

> **new TechnicianController**(`userModel`, `technicianModel`): [`TechnicianController`](../wiki/features.Technician.controller.Class.TechnicianController)

Defined in: [src/features/Technician/controller.ts:36](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L36)

Constructs a new TechnicianController.

#### Parameters

##### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

The user model interface.

##### technicianModel

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

The technician model interface.

#### Returns

[`TechnicianController`](../wiki/features.Technician.controller.Class.TechnicianController)

## Properties

### technicianModel

> **technicianModel**: [`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

Defined in: [src/features/Technician/controller.ts:28](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L28)

***

### userModel

> **userModel**: [`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

Defined in: [src/features/Technician/controller.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L27)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Technician/controller.ts:47](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L47)

Creates a new technician.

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

Defined in: [src/features/Technician/controller.ts:168](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L168)

Deletes a technician by ID.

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

### generateTechniciansIntervention()

> **generateTechniciansIntervention**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Technician/controller.ts:284](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L284)

Generates an intervention report for a specific technician based on the provided parameters.

This asynchronous function retrieves the intervention data for a technician, formats it into
a report, and sends the generated report file as a response in the requested format (e.g., PDF).
The function also supports pagination for retrieving a subset of intervention records.

#### Parameters

##### req

`Request`

The request object containing parameters such as technician ID, pagination details (page, size), and report format.

##### res

`Response`

The response object used to send the generated report or error messages back to the client.

#### Returns

`Promise`\<`void`\>

#### Throws

Will return a 500 status code if an unexpected error occurs during the report generation.

#### Throws

Will return a 400 status code if the requested format is not supported.

Parameters:
- `req.params.id` (string): The ID of the technician whose intervention data is to be retrieved.
- `req.query.page` (number): The page number for paginated results (optional).
- `req.query.size` (number): The number of results per page for paginated results (optional).
- `req.query.format` (string): The desired format of the report file (e.g., 'pdf'). Defaults to 'pdf' if not provided.

Behavior:
- Validates the pagination parameters.
- Fetches intervention data from the database for the specified technician ID and pagination settings.
- Transforms the intervention data into a format suitable for report generation.
- Selects the appropriate plugin to generate the report file based on the requested format.
- Sends the generated report file as an attachment in the HTTP response with appropriate headers.

Response:
- HTTP 200: If the report generation is successful, the response will include the generated report file.
- HTTP 400: If the requested format is not supported.
- HTTP 500: If an internal error occurs during the process.

***

### generateTechniciansPerformance()

> **generateTechniciansPerformance**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Technician/controller.ts:220](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L220)

Asynchronously generates and returns a technicians performance report in the specified format.

#### Parameters

##### req

`Request`

The HTTP request object containing query parameters.

##### res

`Response`

The HTTP response object used to send the generated report or error messages.

#### Returns

`Promise`\<`void`\>

#### Throws

Throws an error if any issue occurs during the report generation process.

Query Parameters:
  - `page` (optional): The page number for pagination.
  - `size` (optional): The size of items per page for pagination.
  - `format` (optional, default is 'pdf'): The file format in which the report should be generated (e.g., pdf, csv).

Response:
  - On success: Returns the performance report as a downloadable file in the specified format with status code 200.
  - On failure:
      - Returns a 400 status code if the specified format is not supported.
      - Returns a 500 status code in case of other errors.

***

### getAll()

> **getAll**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Technician/controller.ts:77](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L77)

Retrieves all technicians.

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

Defined in: [src/features/Technician/controller.ts:95](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L95)

Retrieves a technician by ID.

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

### getInterventionData()

> **getInterventionData**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Technician/controller.ts:146](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L146)

Retrieves technician performance data.

#### Parameters

##### req

`Request`

The HTTP request object.

##### res

`Response`

The HTTP response object.

#### Returns

`Promise`\<`void`\>

***

### getTechniciansPerformance()

> **getTechniciansPerformance**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Technician/controller.ts:190](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L190)

Retrieves the performance data of all technicians.

#### Parameters

##### req

`Request`

The HTTP request object.

##### res

`Response`

The HTTP response object.

#### Returns

`Promise`\<`void`\>

***

### update()

> **update**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Technician/controller.ts:117](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/controller.ts#L117)

Updates a technician by ID.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/controller](../wiki/features.Downtime.controller) / DowntimeController

# Class: DowntimeController

Defined in: [src/features/Downtime/controller.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L23)

Controller for managing downtime-related operations.

## Constructors

### new DowntimeController()

> **new DowntimeController**(`downtimeModel`, `equipmentModel`, `departmentModel`, `userModel`): [`DowntimeController`](../wiki/features.Downtime.controller.Class.DowntimeController)

Defined in: [src/features/Downtime/controller.ts:29](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L29)

#### Parameters

##### downtimeModel

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel)

##### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

##### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

##### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

#### Returns

[`DowntimeController`](../wiki/features.Downtime.controller.Class.DowntimeController)

## Properties

### departmentModel

> **departmentModel**: [`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

Defined in: [src/features/Downtime/controller.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L26)

***

### downtimeModel

> **downtimeModel**: [`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel)

Defined in: [src/features/Downtime/controller.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L24)

***

### equipmentModel

> **equipmentModel**: [`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

Defined in: [src/features/Downtime/controller.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L25)

***

### userModel

> **userModel**: [`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

Defined in: [src/features/Downtime/controller.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L27)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Downtime/controller.ts:47](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L47)

Creates a new downtime record.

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

### delete()

> **delete**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Downtime/controller.ts:198](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L198)

Deletes a downtime record by its composite key.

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

### generateReportLastYear()

> **generateReportLastYear**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Downtime/controller.ts:242](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L242)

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

Defined in: [src/features/Downtime/controller.ts:108](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L108)

Retrieves all downtime records based on the provided filter.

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

### getById()

> **getById**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Downtime/controller.ts:126](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L126)

Retrieves a downtime record by its composite key.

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

### getDowntimeLastYear()

> **getDowntimeLastYear**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Downtime/controller.ts:231](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L231)

Retrieves all downtime records from the last year.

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

Defined in: [src/features/Downtime/controller.ts:159](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/controller.ts#L159)

Updates a downtime record by its composite key.

#### Parameters

##### req

`Request`

The HTTP request object.

##### res

`Response`

The HTTP response object.

#### Returns

`Promise`\<`void`\>

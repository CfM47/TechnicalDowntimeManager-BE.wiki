[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/controller](../wiki/features.Transfer.controller) / TransferController

# Class: TransferController

Defined in: [src/features/Transfer/controller.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L20)

Controller responsible for handling transfer-related operations such as creation,
retrieval, updating, and deletion of transfers.

## Constructors

### new TransferController()

> **new TransferController**(`transferModel`, `userModel`, `equipmentModel`, `departmentModel`): [`TransferController`](../wiki/features.Transfer.controller.Class.TransferController)

Defined in: [src/features/Transfer/controller.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L26)

#### Parameters

##### transferModel

[`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel)

##### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

##### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

##### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

#### Returns

[`TransferController`](../wiki/features.Transfer.controller.Class.TransferController)

## Properties

### departmentModel

> **departmentModel**: [`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

Defined in: [src/features/Transfer/controller.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L24)

***

### equipmentModel

> **equipmentModel**: [`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

Defined in: [src/features/Transfer/controller.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L23)

***

### transferModel

> **transferModel**: [`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel)

Defined in: [src/features/Transfer/controller.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L21)

***

### userModel

> **userModel**: [`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

Defined in: [src/features/Transfer/controller.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L22)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Transfer/controller.ts:42](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L42)

Creates a new transfer.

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

Defined in: [src/features/Transfer/controller.ts:252](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L252)

Deletes a transfer by ID.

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

### generateDepartmentTransferRecord()

> **generateDepartmentTransferRecord**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Transfer/controller.ts:318](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L318)

#### Parameters

##### req

`Request`

##### res

`Response`

#### Returns

`Promise`\<`void`\>

***

### generateEquipmentTransferRecord()

> **generateEquipmentTransferRecord**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Transfer/controller.ts:281](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L281)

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

Defined in: [src/features/Transfer/controller.ts:118](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L118)

Retrieves all transfers.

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

Defined in: [src/features/Transfer/controller.ts:135](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L135)

Retrieves a transfer by ID.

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

Defined in: [src/features/Transfer/controller.ts:169](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/controller.ts#L169)

Updates a transfer by ID.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

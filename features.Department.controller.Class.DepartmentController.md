[Technical Downtime Manager --Backend](../wiki/Home) / [features/Department/controller](../wiki/features.Department.controller) / DepartmentController

# Class: DepartmentController

Defined in: [src/features/Department/controller.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L16)

Controller responsible for handling department-related operations.

## Constructors

### new DepartmentController()

> **new DepartmentController**(`departmentModel`): [`DepartmentController`](../wiki/features.Department.controller.Class.DepartmentController)

Defined in: [src/features/Department/controller.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L19)

#### Parameters

##### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

#### Returns

[`DepartmentController`](../wiki/features.Department.controller.Class.DepartmentController)

## Properties

### departmentModel

> **departmentModel**: [`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

Defined in: [src/features/Department/controller.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L17)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Department/controller.ts:29](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L29)

Creates a new department.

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

Defined in: [src/features/Department/controller.ts:124](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L124)

Deletes a department by its ID.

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

### getAll()

> **getAll**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Department/controller.ts:53](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L53)

Retrieves all departments based on the provided filter.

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

Defined in: [src/features/Department/controller.ts:71](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L71)

Retrieves a department by its ID.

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

Defined in: [src/features/Department/controller.ts:92](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/controller.ts#L92)

Updates a department by its ID.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/controller](../wiki/features.User.controller) / UserController

# Class: UserController

Defined in: [src/features/User/controller.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L16)

Controller class for handling User-related operations.
This class provides methods for creating, retrieving, updating, and deleting users.

## Constructors

### new UserController()

> **new UserController**(`userModel`, `technicianModel`, `departmentModel`): [`UserController`](../wiki/features.User.controller.Class.UserController)

Defined in: [src/features/User/controller.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L26)

Constructor for UserController.

#### Parameters

##### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

The user model to interact with the database.

##### technicianModel

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

The technician model to interact with the database.

##### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

The department model to interact with the database.

#### Returns

[`UserController`](../wiki/features.User.controller.Class.UserController)

## Properties

### departmentModel

> **departmentModel**: [`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

Defined in: [src/features/User/controller.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L19)

***

### technicianModel

> **technicianModel**: [`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

Defined in: [src/features/User/controller.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L18)

***

### userModel

> **userModel**: [`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

Defined in: [src/features/User/controller.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L17)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/User/controller.ts:41](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L41)

Creates a new user.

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

Defined in: [src/features/User/controller.ts:179](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L179)

Deletes a user by ID.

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

Defined in: [src/features/User/controller.ts:95](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L95)

Retrieves all users.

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

Defined in: [src/features/User/controller.ts:112](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L112)

Retrieves a user by ID.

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

Defined in: [src/features/User/controller.ts:133](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/controller.ts#L133)

Updates a user by ID.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

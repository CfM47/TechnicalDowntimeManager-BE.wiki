[Technical Downtime Manager --Backend](../wiki/Home) / [features/Auth/controller](../wiki/features.Auth.controller) / AuthController

# Class: AuthController

Defined in: [src/features/Auth/controller.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Auth/controller.ts#L15)

Controller responsible for handling user authentication actions.

This class provides methods for authenticating users and managing
their authentication-related data, such as signing in and generating tokens.

## Constructors

### new AuthController()

> **new AuthController**(`userModel`): [`AuthController`](../wiki/features.Auth.controller.Class.AuthController)

Defined in: [src/features/Auth/controller.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Auth/controller.ts#L17)

#### Parameters

##### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

#### Returns

[`AuthController`](../wiki/features.Auth.controller.Class.AuthController)

## Methods

### signin()

> **signin**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Auth/controller.ts:31](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Auth/controller.ts#L31)

Signs in a user.

Validates the request body against the signin schema, checks the user's
credentials, generates a token, updates the user's token in the database,
and returns the token along with the user's name and role.

#### Parameters

##### req

`Request`

The request object.

##### res

`Response`

The response object.

#### Returns

`Promise`\<`void`\>

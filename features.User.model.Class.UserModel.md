[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/model](../wiki/features.User.model) / UserModel

# Class: UserModel

Defined in: [src/features/User/model.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/model.ts#L15)

The UserModel class provides methods to interact with the user database.
It implements `IUserModel` and enables CRUD operations for user records.

## Implements

- [`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

## Constructors

### new UserModel()

> **new UserModel**(): [`UserModel`](../wiki/features.User.model.Class.UserModel)

#### Returns

[`UserModel`](../wiki/features.User.model.Class.UserModel)

## Methods

### create()

> **create**(`newUser`): `Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

Defined in: [src/features/User/model.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/model.ts#L21)

Creates a new user in the database.

#### Parameters

##### newUser

The new user data to be inserted.

###### id?

`string`

###### id_department

`string`

###### name

`string`

###### password

`string`

###### role

`string`

###### token?

`null` \| `string`

#### Returns

`Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

The created user or null if creation failed.

#### Implementation of

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel).[`create`](../wiki/Interfaces.IUserModel.Interface.IUserModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/User/model.ts:33](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/model.ts#L33)

Deletes a user from the database.

#### Parameters

##### keys

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

The query keys to identify the user to be deleted.

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel).[`delete`](../wiki/Interfaces.IUserModel.Interface.IUserModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`UserType`](../wiki/features.User.types.Interface.UserType)\>\>

Defined in: [src/features/User/model.ts:44](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/model.ts#L44)

Retrieves all users from the database based on the provided filter.

#### Parameters

##### filter

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

The query filter to apply.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`UserType`](../wiki/features.User.types.Interface.UserType)\>\>

An array of users matching the filter.

#### Implementation of

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel).[`getAll`](../wiki/Interfaces.IUserModel.Interface.IUserModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

Defined in: [src/features/User/model.ts:67](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/model.ts#L67)

Retrieves a user by their ID.

#### Parameters

##### keys

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

The query keys to identify the user.

#### Returns

`Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

The user matching the ID or null if not found.

#### Implementation of

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel).[`getById`](../wiki/Interfaces.IUserModel.Interface.IUserModel#getbyid)

***

### getByName()

> **getByName**(`name`): `Promise`\<`null` \| \{ `id`: `string`; `id_department`: `string`; `name`: `string`; `password`: `string`; `role`: `string`; `token`: `null` \| `string`; \}\>

Defined in: [src/features/User/model.ts:102](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/model.ts#L102)

Retrieves a user by their name.

#### Parameters

##### name

`string`

The name of the user to retrieve.

#### Returns

`Promise`\<`null` \| \{ `id`: `string`; `id_department`: `string`; `name`: `string`; `password`: `string`; `role`: `string`; `token`: `null` \| `string`; \}\>

The user matching the name or null if not found.

#### Implementation of

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel).[`getByName`](../wiki/Interfaces.IUserModel.Interface.IUserModel#getbyname)

***

### update()

> **update**(`keys`, `userData`): `Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

Defined in: [src/features/User/model.ts:84](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/model.ts#L84)

Updates a user in the database.

#### Parameters

##### keys

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

The query keys to identify the user to be updated.

##### userData

`Partial`\<\{ `id`: `string`; `id_department`: `string`; `name`: `string`; `password`: `string`; `role`: `string`; `token`: `null` \| `string`; \}\>

The new data to update the user with.

#### Returns

`Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

The updated user or null if update failed.

#### Implementation of

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel).[`update`](../wiki/Interfaces.IUserModel.Interface.IUserModel#update)

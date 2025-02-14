[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/IUserModel](../wiki/Interfaces.IUserModel) / IUserModel

# Interface: IUserModel

Defined in: [src/Interfaces/IUserModel.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IUserModel.ts#L20)

Defines the IUserModel interface which extends the IRepository interface
to support operations involving User entities.

This interface includes methods for standard repository operations
as well as custom functionality specific to User data.

## Template

The type representing the query structure for fetching Users.

## Template

The type representing the structure of new User objects.

## Template

The type representing an existing User entity.

## Template

The type associated with the categorization of Users.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery), [`NewUser`](../wiki/features.User.schema.TypeAlias.NewUser), [`User`](../wiki/features.User.schema.TypeAlias.User), [`UserType`](../wiki/features.User.types.Interface.UserType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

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

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`UserType`](../wiki/features.User.types.Interface.UserType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`UserType`](../wiki/features.User.types.Interface.UserType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

#### Returns

`Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### getByName()

> **getByName**(`name`): `Promise`\<`null` \| \{ `id`: `string`; `id_department`: `string`; `name`: `string`; `password`: `string`; `role`: `string`; `token`: `null` \| `string`; \}\>

Defined in: [src/Interfaces/IUserModel.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IUserModel.ts#L21)

#### Parameters

##### name

`string`

#### Returns

`Promise`\<`null` \| \{ `id`: `string`; `id_department`: `string`; `name`: `string`; `password`: `string`; `role`: `string`; `token`: `null` \| `string`; \}\>

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`UserQuery`](../wiki/features.User.utils.TypeAlias.UserQuery)

##### rateData

`Partial`\<\{ `id`: `string`; `id_department`: `string`; `name`: `string`; `password`: `string`; `role`: `string`; `token`: `null` \| `string`; \}\>

#### Returns

`Promise`\<`null` \| [`UserType`](../wiki/features.User.types.Interface.UserType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

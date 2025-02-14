[Technical Downtime Manager --Backend](../wiki/Home) / [Interfaces/IDepartmentModel](../wiki/Interfaces.IDepartmentModel) / IDepartmentModel

# Interface: IDepartmentModel

Defined in: [src/Interfaces/IDepartmentModel.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IDepartmentModel.ts#L22)

IDepartmentModel interface.
This interface extends the IRepository interface, providing functionality
specific to department-related data operations.

## Template

The type representing query parameters for department operations.

## Template

The type representing a new department object for creation operations.

## Template

The type representing a department entity.

## Template

The type representing the department type data.

This interface is intended for managing department entities and defining
methods for querying, creating, updating, and deleting department data.

## Extends

- [`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository)\<[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery), [`NewDepartment`](../wiki/features.Department.schema.TypeAlias.NewDepartment), [`Department`](../wiki/features.Department.schema.TypeAlias.Department), [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

## Methods

### create()

> **create**(`newRate`): `Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

Defined in: [src/Interfaces/IRepository.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L13)

#### Parameters

##### newRate

###### id?

`string`

###### name

`string`

#### Returns

`Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`create`](../wiki/Interfaces.IRepository.Interface.IRepository#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/Interfaces/IRepository.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L21)

#### Parameters

##### keys

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

#### Returns

`Promise`\<`void`\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`delete`](../wiki/Interfaces.IRepository.Interface.IRepository#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`, `orderBy`?): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>\>

Defined in: [src/Interfaces/IRepository.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L15)

#### Parameters

##### filter

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

##### orderBy?

`string`

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getAll`](../wiki/Interfaces.IRepository.Interface.IRepository#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

Defined in: [src/Interfaces/IRepository.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L17)

#### Parameters

##### keys

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

#### Returns

`Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`getById`](../wiki/Interfaces.IRepository.Interface.IRepository#getbyid)

***

### update()

> **update**(`keys`, `rateData`): `Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

Defined in: [src/Interfaces/IRepository.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/Interfaces/IRepository.ts#L19)

#### Parameters

##### keys

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

##### rateData

`Partial`\<\{ `id`: `string`; `name`: `string`; \}\>

#### Returns

`Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

#### Inherited from

[`IRepository`](../wiki/Interfaces.IRepository.Interface.IRepository).[`update`](../wiki/Interfaces.IRepository.Interface.IRepository#update)

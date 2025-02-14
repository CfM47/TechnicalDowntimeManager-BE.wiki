[Technical Downtime Manager --Backend](../wiki/Home) / [features/Department/model](../wiki/features.Department.model) / DepartmentModel

# Class: DepartmentModel

Defined in: [src/features/Department/model.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/model.ts#L14)

The DepartmentModel class provides methods to interact with the department database table.
It implements the IDepartmentModel interface and includes functionality for creating,
updating, retrieving, and deleting department records.

## Implements

- [`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

## Constructors

### new DepartmentModel()

> **new DepartmentModel**(): [`DepartmentModel`](../wiki/features.Department.model.Class.DepartmentModel)

#### Returns

[`DepartmentModel`](../wiki/features.Department.model.Class.DepartmentModel)

## Methods

### create()

> **create**(`newDepartment`): `Promise`\<[`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

Defined in: [src/features/Department/model.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/model.ts#L21)

Creates a new department.

#### Parameters

##### newDepartment

The data for the new department.

###### id?

`string`

###### name

`string`

#### Returns

`Promise`\<[`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

The created department.

#### Implementation of

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel).[`create`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel#create)

***

### delete()

> **delete**(`keys`): `Promise`\<`void`\>

Defined in: [src/features/Department/model.ts:30](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/model.ts#L30)

Deletes a department based on the provided keys.

#### Parameters

##### keys

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

The query object containing the keys to identify the department.

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel).[`delete`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel#delete)

***

### getAll()

> **getAll**(`filter`, `pagination`): `Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>\>

Defined in: [src/features/Department/model.ts:42](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/model.ts#L42)

Retrieves all departments based on the provided filter.

#### Parameters

##### filter

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

The query object containing filter criteria.

##### pagination

[`Pagination`](../wiki/utils.Interface.Pagination)

#### Returns

`Promise`\<[`PaginatedResponse`](../wiki/utils.Interface.PaginatedResponse)\<[`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>\>

An array of departments matching the filter criteria.

#### Implementation of

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel).[`getAll`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel#getall)

***

### getById()

> **getById**(`keys`): `Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

Defined in: [src/features/Department/model.ts:67](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/model.ts#L67)

Retrieves a department by its ID.

#### Parameters

##### keys

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

The query object containing the ID of the department.

#### Returns

`Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

The department matching the ID or null if not found.

#### Implementation of

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel).[`getById`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel#getbyid)

***

### update()

> **update**(`keys`, `departmentData`): `Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

Defined in: [src/features/Department/model.ts:84](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/model.ts#L84)

Updates a department based on the provided keys and data.

#### Parameters

##### keys

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

The query object containing the keys to identify the department.

##### departmentData

`Partial`\<\{ `id`: `string`; `name`: `string`; \}\>

The data to update the department with.

#### Returns

`Promise`\<`null` \| [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)\>

The updated department or null if not found.

#### Implementation of

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel).[`update`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel#update)

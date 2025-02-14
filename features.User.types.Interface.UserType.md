[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/types](../wiki/features.User.types) / UserType

# Interface: UserType

Defined in: [src/features/User/types.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/types.ts#L16)

Interface representing a user.

This interface encapsulates the details of a user including their unique identifier, name, associated department, and role.

Properties:
- `id` (string): Unique identifier for the user.
- `name` (string): Full name of the user.
- `department` (DepartmentType): Department to which the user belongs.
- `role` (string): Role or position of the user within the organization.

## Extended by

- [`TechnicianType`](../wiki/features.Technician.types.Interface.TechnicianType)

## Properties

### department

> **department**: [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)

Defined in: [src/features/User/types.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/types.ts#L19)

***

### id

> **id**: `string`

Defined in: [src/features/User/types.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/types.ts#L17)

***

### name

> **name**: `string`

Defined in: [src/features/User/types.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/types.ts#L18)

***

### role

> **role**: `string`

Defined in: [src/features/User/types.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/types.ts#L20)

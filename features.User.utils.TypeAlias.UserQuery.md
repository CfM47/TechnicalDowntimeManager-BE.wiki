[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/utils](../wiki/features.User.utils) / UserQuery

# Type Alias: UserQuery

> **UserQuery**: `object`

Defined in: [src/features/User/utils.ts:51](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/utils.ts#L51)

Represents a query object for filtering user data.

This type is used to define the parameters that can be utilized to filter or search for users
within a system. Each property is optional and provides different criteria for narrowing
down user datasets.

Properties:
- `id`: (Optional) The unique identifier of the user.
- `name`: (Optional) The name of the user.
- `id_department`: (Optional) The identifier of the department the user belongs to.
- `role`: (Optional) The role of the user in the system.
- `token`: (Optional) A token associated with the user, which might be used for authentication or session tracking.

## Type declaration

### id?

> `optional` **id**: `string`

### id\_department?

> `optional` **id\_department**: `string`

### name?

> `optional` **name**: `string`

### role?

> `optional` **role**: `string`

### token?

> `optional` **token**: `string`

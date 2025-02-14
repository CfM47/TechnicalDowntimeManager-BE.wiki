[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/schema](../wiki/features.User.schema) / roles

# Function: roles()

Enum representing the user roles in the application.

This variable is used to define and manage the various roles
that a user can have within the system.

The `userRole` enum contains a set of predefined roles, typically sourced
from the provided `Roles` object, that are essential for access control
and permission handling within the application.

Values of the enum are typically tied to specific functionalities
or access levels in the application.

Usage of this variable ensures consistent role management and
contributes to maintaining a structured permission system.

## Call Signature

> **roles**(): `PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

Defined in: [src/features/User/schema.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/schema.ts#L21)

### Returns

`PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

## Call Signature

> **roles**\<`TName`\>(`name`): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/User/schema.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/schema.ts#L21)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

## Call Signature

> **roles**\<`TName`\>(`name`?): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/User/schema.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/schema.ts#L21)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name?

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

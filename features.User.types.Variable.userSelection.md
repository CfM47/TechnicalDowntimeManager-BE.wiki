[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/types](../wiki/features.User.types) / userSelection

# Variable: userSelection

> `const` **userSelection**: `object`

Defined in: [src/features/User/types.ts:34](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/types.ts#L34)

Represents a user's selection within the system.

## Type declaration

### department

> **department**: `object`

#### department.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### department.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.id`

### name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.name`

### role

> **role**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.role`

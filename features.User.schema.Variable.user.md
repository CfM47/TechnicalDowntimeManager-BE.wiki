[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/schema](../wiki/features.User.schema) / user

# Variable: user

> `const` **user**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/User/schema.ts:33](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/schema.ts#L33)

Defines the 'user' table with the following columns:
- `id`: A UUID primary key with a default random value.
- `name`: A non-null VARCHAR field with a maximum length of 255 characters, representing the user's name.
- `password`: A non-null VARCHAR field with a maximum length of 255 characters, representing the user's password.
- `id_department`: A non-null UUID field that references the `id` column of the `department` table.
- `role`: A non-null field specifying the user's role, using the roles() function.
- `token`: A VARCHAR field representing the user's token.

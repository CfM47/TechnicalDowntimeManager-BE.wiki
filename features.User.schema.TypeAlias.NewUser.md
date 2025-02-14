[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/schema](../wiki/features.User.schema) / NewUser

# Type Alias: NewUser

> **NewUser**: *typeof* `user.$inferInsert`

Defined in: [src/features/User/schema.ts:59](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/schema.ts#L59)

Represents a new user entity type for database insertion based on the structure
defined by the `user` schema and inferred from its insertable properties.

The `NewUser` type is dynamically derived and includes the fields
that align with the database's requirements for creating a new user record.
It ensures type safety and consistency when inserting new user data.

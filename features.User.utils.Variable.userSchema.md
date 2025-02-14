[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/utils](../wiki/features.User.utils) / userSchema

# Variable: userSchema

> `const` **userSchema**: `ZodObject`\<\{ `exp_years`: `ZodOptional`\<`ZodNumber`\>; `id_department`: `ZodString`; `isTechnician`: `ZodBoolean`; `name`: `ZodString`; `password`: `ZodString`; `role`: `ZodEnum`\<\[`string`, `...string[]`\]\>; `specialty`: `ZodOptional`\<`ZodString`\>; `token`: `ZodOptional`\<`ZodString`\>; \}, `"strip"`, `ZodTypeAny`, \{ `exp_years`: `number`; `id_department`: `string`; `isTechnician`: `boolean`; `name`: `string`; `password`: `string`; `role`: `string`; `specialty`: `string`; `token`: `string`; \}, \{ `exp_years`: `number`; `id_department`: `string`; `isTechnician`: `boolean`; `name`: `string`; `password`: `string`; `role`: `string`; `specialty`: `string`; `token`: `string`; \}\>

Defined in: [src/features/User/utils.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/utils.ts#L26)

Schema definition for a user object.

This schema defines the structure and validation rules
for user-related data within the application.

Properties:
- name: Represents the name of the user. It is a required string.
- password: Represents the user's password. It is a required string.
- id_department: A unique identifier for the user's associated department.
  It is required and must be a valid UUID string.
- role: The role assigned to the user. It must be an enumerated value
  within the predefined roles.
- token: An optional string representing the user's authentication token.
- isTechnician: A boolean indicating whether the user holds a technician role.
  It is required.
- exp_years: Represents the user's experience in years. It is an optional
  integer that must be positive.
- specialty: Represents the user's area of expertise. It is an optional string.

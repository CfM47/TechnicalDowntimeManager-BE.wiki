[Technical Downtime Manager --Backend](../wiki/Home) / [features/Auth/utils](../wiki/features.Auth.utils) / signinSchema

# Variable: signinSchema

> `const` **signinSchema**: `ZodObject`\<\{ `name`: `ZodString`; `password`: `ZodString`; \}, `"strip"`, `ZodTypeAny`, \{ `name`: `string`; `password`: `string`; \}, \{ `name`: `string`; `password`: `string`; \}\>

Defined in: [src/features/Auth/utils.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Auth/utils.ts#L17)

Represents the schema definition for the signin data validation.

This schema ensures that the user provides valid data when signing in.
It validates input fields such as `name` and `password` to conform to the required types.

This object uses a validation library to enforce the following rules:
- `name`: Must be a string.
- `password`: Must be a string.

[Technical Downtime Manager --Backend](../wiki/Home) / [utils](../wiki/utils) / validate

# Function: validate()

> **validate**\<`T`\>(`object`, `schema`): `SafeParseReturnType`\<`T`, `T`\>

Defined in: [src/utils.ts:36](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L36)

Validates an object against a given schema.

## Type Parameters

• **T**

## Parameters

### object

`any`

The object to be validated.

### schema

`ZodType`\<`T`\>

The schema used for validation.

## Returns

`SafeParseReturnType`\<`T`, `T`\>

The result of the validation, including success status and parsed data or errors.

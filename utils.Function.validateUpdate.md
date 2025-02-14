[Technical Downtime Manager --Backend](../wiki/Home) / [utils](../wiki/utils) / validateUpdate

# Function: validateUpdate()

> **validateUpdate**\<`T`\>(`object`, `schema`): `SafeParseReturnType`\<\{ \[k in string \| number \| symbol\]: baseObjectInputType\<\{ \[k in string \| number \| symbol\]: ZodOptional\<T\[k\]\> \}\>\[k\] \}, \{ \[k in string \| number \| symbol\]: addQuestionMarks\<baseObjectOutputType\<\{ \[k in string \| number \| symbol\]: ZodOptional\<T\[k\]\> \}\>, any\>\[k\] \}\>

Defined in: [src/utils.ts:47](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L47)

Validates and partially updates an object against a specified Zod schema.

## Type Parameters

• **T** *extends* `ZodRawShape`

## Parameters

### object

`any`

The object to be validated and updated.

### schema

`ZodObject`\<`T`\>

The Zod schema used for validation and partial updates.

## Returns

`SafeParseReturnType`\<\{ \[k in string \| number \| symbol\]: baseObjectInputType\<\{ \[k in string \| number \| symbol\]: ZodOptional\<T\[k\]\> \}\>\[k\] \}, \{ \[k in string \| number \| symbol\]: addQuestionMarks\<baseObjectOutputType\<\{ \[k in string \| number \| symbol\]: ZodOptional\<T\[k\]\> \}\>, any\>\[k\] \}\>

The result of the validation, containing either the validated data or error details.

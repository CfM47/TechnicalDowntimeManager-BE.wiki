[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/schema](../wiki/features.Downtime.schema) / status

# Function: status()

Represents the enumeration status for downtime states, utilizing the provided `downtimeStatus` key and `DowntimeStatuses` object.

This variable is used to define and manage specific downtime statuses in the application by creating a typed and standardized set of enum values.

It ensures that only predefined statuses from `DowntimeStatuses` may be used, enhancing maintainability and reducing potential errors.

## Call Signature

> **status**(): `PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Downtime/schema.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/schema.ts#L14)

### Returns

`PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

## Call Signature

> **status**\<`TName`\>(`name`): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Downtime/schema.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/schema.ts#L14)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

## Call Signature

> **status**\<`TName`\>(`name`?): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Downtime/schema.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/schema.ts#L14)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name?

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

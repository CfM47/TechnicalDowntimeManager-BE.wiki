[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/schema](../wiki/features.Transfer.schema) / status

# Function: status()

Represents the current state or progress of an object or operation.

The `status` variable is a PostgreSQL enum that defines a set of predefined constants
within the `statuses` category. It is used to enforce and manage a fixed set of
allowable statuses defined by the `TransferStatuses` enumeration.

Typically used to represent the state transitions or labels associated with
a transfer-like operation or similar processes within the application.

## Call Signature

> **status**(): `PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Transfer/schema.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/schema.ts#L17)

### Returns

`PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

## Call Signature

> **status**\<`TName`\>(`name`): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Transfer/schema.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/schema.ts#L17)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

## Call Signature

> **status**\<`TName`\>(`name`?): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Transfer/schema.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/schema.ts#L17)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name?

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/schema](../wiki/features.Equipment.schema) / status

# Function: status()

Represents the status of equipment within the `equipmentState` enum.
The variable `status` is constructed using `pgEnum` and utilizes the predefined set
of statuses provided by `EquipmentStatuses`.

This variable is intended to manage the operational states or conditions of equipment
in the application.

## Call Signature

> **status**(): `PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Equipment/schema.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/schema.ts#L23)

### Returns

`PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

## Call Signature

> **status**\<`TName`\>(`name`): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Equipment/schema.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/schema.ts#L23)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

## Call Signature

> **status**\<`TName`\>(`name`?): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Equipment/schema.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/schema.ts#L23)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name?

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

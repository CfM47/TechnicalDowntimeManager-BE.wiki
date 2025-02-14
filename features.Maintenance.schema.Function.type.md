[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/schema](../wiki/features.Maintenance.schema) / type

# Function: type()

Represents an enumerated PostgreSQL type named 'maintenanceType' that is created using the provided `MaintenanceTypes`.
This type is typically used to define a set of constant values in the database for maintenance types.

## Param

Enumeration name.

## Param

The set of values to define the enum type.

## Call Signature

> **type**(): `PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Maintenance/schema.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/schema.ts#L15)

### Returns

`PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

## Call Signature

> **type**\<`TName`\>(`name`): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Maintenance/schema.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/schema.ts#L15)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

## Call Signature

> **type**\<`TName`\>(`name`?): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Maintenance/schema.ts:15](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/schema.ts#L15)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name?

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

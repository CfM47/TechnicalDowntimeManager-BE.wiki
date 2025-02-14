[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/schema](../wiki/features.Equipment.schema) / type

# Function: type()

Represents an enumeration type for 'equipmentType' based on the provided EquipmentTypes.
This type can be used to define or enforce specific values for equipment type identifiers within the system.

## Param

A specific value from the predefined EquipmentTypes enumeration.

## Call Signature

> **type**(): `PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Equipment/schema.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/schema.ts#L12)

### Returns

`PgEnumColumnBuilderInitial`\<`""`, \[`string`, `...string[]`\]\>

## Call Signature

> **type**\<`TName`\>(`name`): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Equipment/schema.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/schema.ts#L12)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

## Call Signature

> **type**\<`TName`\>(`name`?): `PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

Defined in: [src/features/Equipment/schema.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/schema.ts#L12)

### Type Parameters

• **TName** *extends* `string`

### Parameters

#### name?

`TName`

### Returns

`PgEnumColumnBuilderInitial`\<`TName`, \[`string`, `...string[]`\]\>

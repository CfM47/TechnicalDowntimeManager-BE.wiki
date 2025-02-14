[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/types](../wiki/features.Equipment.types) / EquipmentOrderBy

# Variable: EquipmentOrderBy

> `const` **EquipmentOrderBy**: `object`

Defined in: [src/features/Equipment/types.ts:90](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L90)

Represents an object that specifies ordering for equipment-related operations.
Contains properties used to define sorting criteria.

## Type declaration

### date

> **date**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.acquisition_date`

### name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.name`

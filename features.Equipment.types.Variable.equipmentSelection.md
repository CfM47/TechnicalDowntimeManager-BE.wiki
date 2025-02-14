[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/types](../wiki/features.Equipment.types) / equipmentSelection

# Variable: equipmentSelection

> `const` **equipmentSelection**: `object`

Defined in: [src/features/Equipment/types.ts:54](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L54)

Represents the selection of equipment with its associated details.

## Type declaration

### acquisition\_date

> **acquisition\_date**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.acquisition_date`

### department

> **department**: `object`

#### department.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.id_department`

#### department.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.id`

### name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.name`

### status

> **status**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.status`

### type

> **type**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.type`

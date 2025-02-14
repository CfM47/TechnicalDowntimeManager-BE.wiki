[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/types](../wiki/features.Equipment.types) / equipmentsWithMaintenancesSelection

# Variable: equipmentsWithMaintenancesSelection

> `const` **equipmentsWithMaintenancesSelection**: `object`

Defined in: [src/features/Equipment/types.ts:78](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L78)

Represents the selection of equipments along with their maintenance count.

Combines the equipment selection object with an additional property `totalMaintenances`,
which indicates the total number of maintenance activities associated with the equipment.

This object is used to provide a detailed view of equipment data, integrating maintenance statistics.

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

### totalMaintenances

> **totalMaintenances**: `SQL`\<`number`\>

### type

> **type**: `PgColumn`\<\{\}, \{\}, \{\}\> = `equipment.type`

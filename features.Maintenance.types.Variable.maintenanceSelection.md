[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/types](../wiki/features.Maintenance.types) / maintenanceSelection

# Variable: maintenanceSelection

> `const` **maintenanceSelection**: `object`

Defined in: [src/features/Maintenance/types.ts:41](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/types.ts#L41)

Represents a maintenance selection object containing details about the technician, equipment,
and maintenance specifics such as date, type, and cost.

## Type declaration

### cost

> **cost**: `PgColumn`\<\{\}, \{\}, \{\}\> = `maintenance.cost`

### date

> **date**: `PgColumn`\<\{\}, \{\}, \{\}\> = `maintenance.date`

### equipment

> **equipment**: `object`

#### equipment.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `maintenance.id_equipment`

#### equipment.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### technician

> **technician**: `object`

#### technician.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `maintenance.id_technician`

#### technician.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.name`

### type

> **type**: `PgColumn`\<\{\}, \{\}, \{\}\> = `maintenance.type`

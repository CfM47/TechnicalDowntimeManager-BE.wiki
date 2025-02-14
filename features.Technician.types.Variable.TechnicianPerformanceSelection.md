[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/types](../wiki/features.Technician.types) / TechnicianPerformanceSelection

# Variable: TechnicianPerformanceSelection

> `const` **TechnicianPerformanceSelection**: `object`

Defined in: [src/features/Technician/types.ts:52](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/types.ts#L52)

Represents the performance data of a technician with key metrics.

## Type declaration

### id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `technician.id_user`

### name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.name`

### score\_avg

> **score\_avg**: `Aliased`\<`number`\>

### total\_maintenances

> **total\_maintenances**: `SQL`\<`number`\>

### total\_rates

> **total\_rates**: `SQL`\<`number`\>

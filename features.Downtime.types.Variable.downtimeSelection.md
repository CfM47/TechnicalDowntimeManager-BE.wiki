[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/types](../wiki/features.Downtime.types) / downtimeSelection

# Variable: downtimeSelection

> `const` **downtimeSelection**: `object`

Defined in: [src/features/Downtime/types.ts:60](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L60)

Represents the selected downtime information.

## Type declaration

### cause

> **cause**: `PgColumn`\<\{\}, \{\}, \{\}\> = `downtime.cause`

### date

> **date**: `PgColumn`\<\{\}, \{\}, \{\}\> = `downtime.date`

### dep\_receiver

> **dep\_receiver**: `object`

#### dep\_receiver.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `downtime.id_dep_receiver`

#### dep\_receiver.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\> = `department.name`

### equipment

> **equipment**: `object`

#### equipment.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `downtime.id_equipment`

#### equipment.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### receiver

> **receiver**: `object`

#### receiver.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `downtime.id_receiver`

#### receiver.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### sender

> **sender**: `object`

#### sender.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `downtime.id_sender`

#### sender.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### status

> **status**: `PgColumn`\<\{\}, \{\}, \{\}\> = `downtime.status`

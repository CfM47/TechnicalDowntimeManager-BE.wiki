[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/types](../wiki/features.Transfer.types) / transferSelection

# Variable: transferSelection

> `const` **transferSelection**: `object`

Defined in: [src/features/Transfer/types.ts:56](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L56)

Represents the selection object for transferring resources or equipment between entities.

## Type declaration

### date

> **date**: `PgColumn`\<\{\}, \{\}, \{\}\> = `transfer.date`

### equipment

> **equipment**: `object` = `equipmentInfoSelection`

#### equipment.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### equipment.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### origin\_dep

> **origin\_dep**: `object`

#### origin\_dep.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### origin\_dep.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### receiver

> **receiver**: `object`

#### receiver.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### receiver.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### receiver\_dep

> **receiver\_dep**: `object`

#### receiver\_dep.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### receiver\_dep.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### sender

> **sender**: `object`

#### sender.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### sender.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### status

> **status**: `PgColumn`\<\{\}, \{\}, \{\}\> = `transfer.status`

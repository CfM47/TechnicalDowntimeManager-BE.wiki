[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/types](../wiki/features.Rate.types) / rateSelection

# Variable: rateSelection

> `const` **rateSelection**: `object`

Defined in: [src/features/Rate/types.ts:52](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/types.ts#L52)

Represents the selection data used for rating, containing information
about the technician, user, and the associated details of the rating.

## Type declaration

### comment

> **comment**: `PgColumn`\<\{\}, \{\}, \{\}\> = `rate.comment`

### date

> **date**: `PgColumn`\<\{\}, \{\}, \{\}\> = `rate.date`

### score

> **score**: `PgColumn`\<\{\}, \{\}, \{\}\> = `rate.score`

### technician

> **technician**: `object`

#### technician.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### technician.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### user

> **user**: `object`

#### user.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### user.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/types](../wiki/features.Technician.types) / technicianSelection

# Variable: technicianSelection

> `const` **technicianSelection**: `object`

Defined in: [src/features/Technician/types.ts:134](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/types.ts#L134)

Represents the selection of a technician with various details.

## Type declaration

### department

> **department**: `object`

#### department.id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\>

#### department.name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\>

### exp\_years

> **exp\_years**: `PgColumn`\<\{\}, \{\}, \{\}\> = `technician.exp_years`

### id

> **id**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.id`

### name

> **name**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.name`

### role

> **role**: `PgColumn`\<\{\}, \{\}, \{\}\> = `user.role`

### specialty

> **specialty**: `PgColumn`\<\{\}, \{\}, \{\}\> = `technician.specialty`

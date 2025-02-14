[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/schema](../wiki/features.Rate.schema) / rate

# Variable: rate

> `const` **rate**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/Rate/schema.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/schema.ts#L20)

Represents the `rate` table schema.

This table is used to store rating information.

Columns:
- `id_technician`: Unique identifier for the technician being rated. Cannot be null and references the `id_user` column in the `technician` table.
- `id_user`: Unique identifier for the user providing the rating. Cannot be null and references the `id` column in the `user` table.
- `date`: The timestamp of when the rating was provided. Cannot be null and defaults to the current timestamp.
- `comment`: A textual comment associated with the rating. Cannot be null and has a maximum length of 255 characters.
- `score`: An integer representing the rating score. Cannot be null.

Constraints:
- The primary key consists of the `id_technician`, `id_user`, and `date` columns.

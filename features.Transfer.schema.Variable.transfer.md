[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/schema](../wiki/features.Transfer.schema) / transfer

# Variable: transfer

> `const` **transfer**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/Transfer/schema.ts:37](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/schema.ts#L37)

Represents the `transfer` table structure in the database.

This table stores information about equipment transfers between departments, including sender, receiver,
equipment details, and transfer status.

Table Columns:
- `id_sender`: UUID referencing the `id` column in the `user` table. Represents the user initiating the transfer. Cannot be null.
- `id_receiver`: UUID referencing the `id` column in the `user` table. Represents the user receiving the transfer. Cannot be null.
- `id_equipment`: UUID referencing the `id` column in the `equipment` table. Represents the equipment being transferred. Cannot be null.
- `date`: Timestamp representing the date of the transfer. Cannot be null and defaults to the current timestamp if not provided.
- `id_origin_dep`: UUID referencing the `id` column in the `department` table. Represents the originating department. Cannot be null.
- `id_receiver_dep`: UUID referencing the `id` column in the `department` table. Represents the receiving department. Cannot be null.
- `status`: Represents the status of the transfer. Cannot be null.

Table Constraints:
- Primary Key: Encompasses the combination of `id_sender`, `id_receiver`, `id_equipment`, `date`, `id_origin_dep`, and `id_receiver_dep` for ensuring uniqueness.

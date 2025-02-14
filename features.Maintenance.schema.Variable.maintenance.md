[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/schema](../wiki/features.Maintenance.schema) / maintenance

# Variable: maintenance

> `const` **maintenance**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/Maintenance/schema.ts:30](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/schema.ts#L30)

Represents the 'maintenance' table in the database, containing details about equipment maintenance records.

Fields:
- `id_technician`: A UUID referencing the unique identifier of the technician responsible for the maintenance. This field is mandatory and is a foreign key referencing the `id_user` column in the `technician` table.
- `id_equipment`: A UUID referencing the unique identifier of the equipment being maintained. This field is mandatory and is a foreign key referencing the `id` column in the `equipment` table.
- `date`: A timestamp indicating the date and time when the maintenance occurred. This field is mandatory, defaults to the current date and time, and is stored as a string.
- `type`: Represents the type of maintenance performed. This field is mandatory.
- `cost`: Represents the cost associated with the maintenance. This field is a real number and is mandatory.

Primary Key:
- Combines the `id_technician`, `id_equipment`, and `date` columns to uniquely identify a maintenance record.

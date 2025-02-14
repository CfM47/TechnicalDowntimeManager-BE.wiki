[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/schema](../wiki/features.Technician.schema) / technician

# Variable: technician

> `const` **technician**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/Technician/schema.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/schema.ts#L18)

Represents the database table `technician` with its associated fields and constraints.

Fields:
- `id_user`: A UUID field serving as the primary key, referencing the `id` field of the `user` table.
             Includes a cascade delete operation when the referenced user is deleted.
- `exp_years`: An integer field representing the number of years of experience of the technician.
               This field cannot be null.
- `specialty`: A varchar field representing the specialty of the technician,
               with a maximum length of 255 characters. This field cannot be null.

This table is used to store information about technicians, their user account references,
years of experience, and areas of specialization.

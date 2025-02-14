[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/schema](../wiki/features.Equipment.schema) / equipment

# Variable: equipment

> `const` **equipment**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/Equipment/schema.ts:38](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/schema.ts#L38)

Represents the 'equipment' table in the database.

The table is used to store information about various pieces of equipment, along with their relevant metadata.

Fields:
- id: The unique identifier for the equipment. It is a primary key and is automatically generated as a random UUID.
- name: The name of the equipment. It is a non-null string with a maximum length of 255 characters.
- type: The type/category of the equipment. It is a non-null field.
- status: The current status of the equipment. It is a non-null field.
- id_department: A foreign key referencing the ID of the associated department in the 'department' table. It is a non-null UUID.
- acquisition_date: The timestamp indicating when the equipment was acquired. It defaults to the current timestamp and cannot be null.

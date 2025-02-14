[Technical Downtime Manager --Backend](../wiki/Home) / [features/Department/schema](../wiki/features.Department.schema) / department

# Variable: department

> `const` **department**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/Department/schema.ts:10](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/schema.ts#L10)

Represents the schema definition for the "department" table in the database.
This table contains the following columns:

- id: A UUID serving as the primary key. It is non-nullable and gets a default random value if not provided.
- name: A string column with a maximum length of 255 characters. This field is non-nullable.

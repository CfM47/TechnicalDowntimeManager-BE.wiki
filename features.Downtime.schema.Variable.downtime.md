[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/schema](../wiki/features.Downtime.schema) / downtime

# Variable: downtime

> `const` **downtime**: `PgTableWithColumns`\<\{\}\>

Defined in: [src/features/Downtime/schema.ts:40](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/schema.ts#L40)

Represents the 'downtime' table schema.

The downtime table keeps a record of equipment downtime incidents, along with metadata
about the sender, receiver, equipment involved, the affected department, time of the event,
current status, and cause of downtime.

Table Columns:
- id_sender: A UUID representing the sender's user id. This value is non-nullable and references the 'id' column of the user table.
- id_receiver: A UUID representing the receiver's user id. This value is non-nullable and references the 'id' column of the user table.
- id_equipment: A UUID identifying the specific equipment involved in the downtime. This value is non-nullable and references the 'id' column of the equipment table.
- date: A timestamp indicating the date and time of the downtime. Its format is a string, it is non-nullable, and has a default value of the current time.
- id_dep_receiver: A UUID identifying the department that received the downtime report. This value is non-nullable and references the 'id' column of the department table.
- status: Represents the current status of the downtime incident. This column is non-nullable.
- cause: A string (maximum 255 characters) describing the cause of the downtime. This value is non-nullable.

Primary Key:
The primary key for this table is a composite key consisting of the following columns:
- id_sender
- id_receiver
- id_equipment
- date
- id_dep_receiver

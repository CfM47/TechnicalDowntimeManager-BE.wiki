[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/utils](../wiki/features.Technician.utils) / TechnicianQueryBuilder

# Function: TechnicianQueryBuilder()

> **TechnicianQueryBuilder**(`query`): `SQL`\<`unknown`\>[]

Defined in: [src/features/Technician/utils.ts:52](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/utils.ts#L52)

Builds an array of SQL filter conditions for querying technicians based on the provided query criteria.

## Parameters

### query

[`TechnicianQuery`](../wiki/features.Technician.utils.TypeAlias.TechnicianQuery)

An object containing the query parameters to filter technician records.
                                  It may include the following properties:
                                  - id_user: The user ID of the technician.
                                  - exp_years: The number of years of experience the technician has.
                                  - specialty: The specialty field of the technician.

## Returns

`SQL`\<`unknown`\>[]

An array of SQL filter conditions derived from the provided query parameters.

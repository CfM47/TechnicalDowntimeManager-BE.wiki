[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/utils](../wiki/features.Maintenance.utils) / MaintenanceQueryBuilder

# Function: MaintenanceQueryBuilder()

> **MaintenanceQueryBuilder**(`query`): `SQL`\<`unknown`\>[]

Defined in: [src/features/Maintenance/utils.ts:59](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/utils.ts#L59)

Builds an array of SQL filters based on the provided MaintenanceQuery object.

## Parameters

### query

[`MaintenanceQuery`](../wiki/features.Maintenance.utils.TypeAlias.MaintenanceQuery)

An object containing maintenance query parameters such as technician ID, equipment ID, date, type, and cost.

## Returns

`SQL`\<`unknown`\>[]

An array of SQL filter conditions derived from the given query parameters.

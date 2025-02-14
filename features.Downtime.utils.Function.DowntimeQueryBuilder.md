[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/utils](../wiki/features.Downtime.utils) / DowntimeQueryBuilder

# Function: DowntimeQueryBuilder()

> **DowntimeQueryBuilder**(`query`): `SQL`\<`unknown`\>[]

Defined in: [src/features/Downtime/utils.ts:74](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/utils.ts#L74)

Builds and returns an array of SQL filters based on the given downtime query parameters.

## Parameters

### query

[`DowntimeQuery`](../wiki/features.Downtime.utils.TypeAlias.DowntimeQuery)

An object containing various filter criteria for downtime records,
including id_sender, id_receiver, id_equipment, date, id_dep_receiver, status, and cause.

## Returns

`SQL`\<`unknown`\>[]

An array of SQL filters that can be used to query downtime records.

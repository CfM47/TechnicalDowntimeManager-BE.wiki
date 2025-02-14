[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/utils](../wiki/features.Rate.utils) / RateQueryBuilder

# Function: RateQueryBuilder()

> **RateQueryBuilder**(`query`): `SQL`\<`unknown`\>[]

Defined in: [src/features/Rate/utils.ts:51](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/utils.ts#L51)

Builds an array of SQL filter conditions based on the provided RateQuery parameters.
Each non-null parameter in the RateQuery object adds a corresponding filter condition.

## Parameters

### query

[`RateQuery`](../wiki/features.Rate.utils.TypeAlias.RateQuery)

An object representing filtering criteria for the rate query.
It may contain properties such as id_user, id_technician, comment, score, and date.

## Returns

`SQL`\<`unknown`\>[]

An array of SQL conditions based on the provided query parameters.

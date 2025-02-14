[Technical Downtime Manager --Backend](../wiki/Home) / [utils](../wiki/utils) / countTableRows

# Function: countTableRows()

> **countTableRows**(`table`, `filter`): `Promise`\<`number`\>

Defined in: [src/utils.ts:135](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L135)

Counts the number of rows in the specified table that match the given filters.

## Parameters

### table

`PgTable`

The database table to count rows from.

### filter

`SQL`\<`unknown`\>[]

An array of SQL filter conditions to apply to the query.

## Returns

`Promise`\<`number`\>

A promise that resolves to the number of rows matching the filters.

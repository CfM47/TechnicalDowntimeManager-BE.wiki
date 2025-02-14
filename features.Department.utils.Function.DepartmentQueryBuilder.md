[Technical Downtime Manager --Backend](../wiki/Home) / [features/Department/utils](../wiki/features.Department.utils) / DepartmentQueryBuilder

# Function: DepartmentQueryBuilder()

> **DepartmentQueryBuilder**(`query`): `SQL`\<`unknown`\>[]

Defined in: [src/features/Department/utils.ts:35](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/utils.ts#L35)

Constructs an array of SQL filter conditions based on the specified department query.

## Parameters

### query

[`DepartmentQuery`](../wiki/features.Department.utils.TypeAlias.DepartmentQuery)

The query object containing department filter criteria such as `id` and `name`.

## Returns

`SQL`\<`unknown`\>[]

An array of SQL filter conditions derived from the query.

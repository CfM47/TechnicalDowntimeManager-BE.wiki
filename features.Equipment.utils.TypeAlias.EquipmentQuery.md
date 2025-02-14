[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/utils](../wiki/features.Equipment.utils) / EquipmentQuery

# Type Alias: EquipmentQuery

> **EquipmentQuery**: `object`

Defined in: [src/features/Equipment/utils.ts:58](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/utils.ts#L58)

A type representing a query for filtering equipment records.

This type defines the possible fields that can be used to filter equipment information
when querying a data source. Each field is optional, allowing selective querying based on
specified criteria.

## Type declaration

### acquisition\_date?

> `optional` **acquisition\_date**: `string`

### id?

> `optional` **id**: `string`

### id\_department?

> `optional` **id\_department**: `string`

### name?

> `optional` **name**: `string`

### status?

> `optional` **status**: `string`

### type?

> `optional` **type**: `string`

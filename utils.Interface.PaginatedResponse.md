[Technical Downtime Manager --Backend](../wiki/Home) / [utils](../wiki/utils) / PaginatedResponse

# Interface: PaginatedResponse\<T\>

Defined in: [src/utils.ts:111](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L111)

Represents a generic paginated response.

This interface is used to model the structure of a paginated result set,
which includes the items for the current page, pagination details,
and total count of items.

## Type Parameters

• **T**

The type of items contained in the response.

## Properties

### items

> **items**: `T`[]

Defined in: [src/utils.ts:112](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L112)

The list of items for the current page.

***

### page

> **page**: `number`

Defined in: [src/utils.ts:113](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L113)

The current page number.

***

### size

> **size**: `number`

Defined in: [src/utils.ts:114](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L114)

The number of items per page.

***

### total

> **total**: `number`

Defined in: [src/utils.ts:115](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L115)

The total number of available items across all pages.

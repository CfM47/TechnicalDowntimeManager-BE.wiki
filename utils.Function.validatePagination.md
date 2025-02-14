[Technical Downtime Manager --Backend](../wiki/Home) / [utils](../wiki/utils) / validatePagination

# Function: validatePagination()

> **validatePagination**(`page`, `size`): [`Pagination`](../wiki/utils.Interface.Pagination)

Defined in: [src/utils.ts:92](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L92)

Validates and processes pagination parameters.

This function takes in potential page and size parameters, parses them as integers,
and returns an object containing the validated pagination data. If the provided
parameters are invalid or not provided, default pagination values are used instead.

## Parameters

### page

`any`

The current page number, provided as input.

### size

`any`

The number of items per page, provided as input.

## Returns

[`Pagination`](../wiki/utils.Interface.Pagination)

An object containing the validated page and size values.

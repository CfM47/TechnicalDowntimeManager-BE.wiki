[Technical Downtime Manager --Backend](../wiki/Home) / [utils](../wiki/utils) / ErrorMessage

# Function: ErrorMessage()

> **ErrorMessage**(`e`): `object`

Defined in: [src/utils.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/utils.ts#L25)

Represents a function to generate a standardized error message object.

This function takes any input and returns an object containing a
message property. If the input is an instance of the Error class, the
message property will contain the message of the error. Otherwise, it
will default to a generic error message.

## Parameters

### e

`any`

The input value, expected to be an error object or other data.

## Returns

`object`

An object containing the error message as a string.

### message

> **message**: `string`

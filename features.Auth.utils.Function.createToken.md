[Technical Downtime Manager --Backend](../wiki/Home) / [features/Auth/utils](../wiki/features.Auth.utils) / createToken

# Function: createToken()

> **createToken**(`name`): `string`

Defined in: [src/features/Auth/utils.ts:43](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Auth/utils.ts#L43)

Generates a JSON Web Token (JWT) for the given user name.

## Parameters

### name

`string`

The name of the user for whom the token is being generated.

## Returns

`string`

A signed JWT that includes the user's name and has a 24-hour expiration time.

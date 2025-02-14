[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/controller](../wiki/features.Rate.controller) / RateController

# Class: RateController

Defined in: [src/features/Rate/controller.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L12)

RateController is responsible for managing operations related to rates, including creating,
fetching, updating, and deleting rates in the system. It interacts with rate and user models
to perform these operations and handles request and response objects.

## Constructors

### new RateController()

> **new RateController**(`rateModel`, `userModel`): [`RateController`](../wiki/features.Rate.controller.Class.RateController)

Defined in: [src/features/Rate/controller.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L16)

#### Parameters

##### rateModel

[`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel)

##### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

#### Returns

[`RateController`](../wiki/features.Rate.controller.Class.RateController)

## Properties

### rateModel

> **rateModel**: [`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel)

Defined in: [src/features/Rate/controller.ts:13](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L13)

***

### userModel

> **userModel**: [`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

Defined in: [src/features/Rate/controller.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L14)

## Methods

### create()

> **create**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Rate/controller.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L27)

Creates a new rate.

#### Parameters

##### req

`Request`

The request object containing the rate data.

##### res

`Response`

The response object to send the result.

#### Returns

`Promise`\<`void`\>

***

### delete()

> **delete**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Rate/controller.ts:174](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L174)

Deletes a rate by its ID.

#### Parameters

##### req

`Request`

The request object containing the rate ID.

##### res

`Response`

The response object to send the result.

#### Returns

`Promise`\<`void`\>

***

### getAll()

> **getAll**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Rate/controller.ts:72](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L72)

Retrieves all rates based on the provided filter.

#### Parameters

##### req

`Request`

The request object containing the filter criteria.

##### res

`Response`

The response object to send the result.

#### Returns

`Promise`\<`void`\>

***

### getById()

> **getById**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Rate/controller.ts:90](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L90)

Retrieves a rate by its ID.

#### Parameters

##### req

`Request`

The request object containing the rate ID.

##### res

`Response`

The response object to send the result.

#### Returns

`Promise`\<`void`\>

***

### update()

> **update**(`req`, `res`): `Promise`\<`void`\>

Defined in: [src/features/Rate/controller.ts:113](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/controller.ts#L113)

Updates a rate by its ID.

#### Parameters

##### req

`Request`

The request object containing the rate ID and update data.

##### res

`Response`

The response object to send the result.

#### Returns

`Promise`\<`void`\>

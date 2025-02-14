[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/router](../wiki/features.Rate.router) / rateRouter

# Function: rateRouter()

> **rateRouter**(`rateModel`, `userModel`): `Router`

Defined in: [src/features/Rate/router.ts:225](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/router.ts#L225)

Defines a rateRouter to handle rate-related HTTP requests and routes.

## Parameters

### rateModel

[`IRateModel`](../wiki/Interfaces.IRateModel.Interface.IRateModel)

The rate model interface for interacting with rate data.

### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

The user model interface for interacting with user data.

## Returns

`Router`

An Express router instance configured with rate-related routes.

Routes:
- POST /: Creates a new rate entry.
- GET /: Retrieves all rate entries.
- GET /:id_technician/:id_user/:date: Retrieves a specific rate entry by technician ID, user ID, and date.
- PUT /:id_technician/:id_user/:date: Updates a specific rate entry by technician ID, user ID, and date.
- DELETE /:id_technician/:id_user/:date: Deletes a specific rate entry by technician ID, user ID, and date.

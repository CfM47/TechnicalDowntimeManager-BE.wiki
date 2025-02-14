[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/router](../wiki/features.User.router) / userRouter

# Function: userRouter()

> **userRouter**(`userModel`, `technicianModel`, `departmentModel`): `Router`

Defined in: [src/features/User/router.ts:216](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/router.ts#L216)

Factory function to create a user router for handling user-related HTTP routes.

## Parameters

### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

The data model for user entities.

### technicianModel

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

The data model for technician entities.

### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

The data model for department entities.

## Returns

`Router`

A configured express router with user-related endpoints.

The router provides the following endpoints:
- POST `/` to create a new user.
- GET `/` to retrieve all users.
- GET `/:id` to retrieve a user by ID.
- PUT `/:id` to update a user by ID.
- DELETE `/:id` to delete a user by ID.

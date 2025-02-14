[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/router](../wiki/features.Downtime.router) / downtimeRouter

# Function: downtimeRouter()

> **downtimeRouter**(`downtimeModel`, `departmentModel`, `equipmentModel`, `userModel`): `Router`

Defined in: [src/features/Downtime/router.ts:263](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/router.ts#L263)

A function that creates and configures an Express router to handle
downtime-related operations. This router provides endpoints for
creating, retrieving, updating, deleting, and generating reports on
downtime data, as well as retrieving downtime data for the last year.

## Parameters

### downtimeModel

[`IDowntimeModel`](../wiki/Interfaces.IDowntimeModel.Interface.IDowntimeModel)

The model used to interact with downtime records in the database.

### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

The model used to interact with department data in the database.

### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

The model used to interact with equipment data in the database.

### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

The model used to interact with user data in the database.

## Returns

`Router`

An Express router configured with downtime-related routes.

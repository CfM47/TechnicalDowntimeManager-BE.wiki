[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/router](../wiki/features.Transfer.router) / transferRouter

# Function: transferRouter()

> **transferRouter**(`transferModel`, `userModel`, `equipmentModel`, `departmentModel`): `Router`

Defined in: [src/features/Transfer/router.ts:319](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/router.ts#L319)

Configures and returns an express router for handling transfer-related operations.

## Parameters

### transferModel

[`ITransferModel`](../wiki/Interfaces.ITransferModel.Interface.ITransferModel)

The model responsible for handling transfer data.

### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

The model responsible for handling user data.

### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

The model responsible for handling equipment data.

### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

The model responsible for handling department data.

## Returns

`Router`

An express router instance, configured with routes for transfer-related operations.

The router provides the following endpoints:
- POST and GET requests to `/`: Handles creation of a new transfer and retrieval of all transfers.
- GET request to `/equipment-record/report`: Generates and retrieves a report of equipment transfer records.
- GET request to `/department-record/report`: Generates and retrieves a report of department transfer records.
- GET, PUT, and DELETE requests to
  `/:id_sender/:id_receiver/:id_equipment/:date/:id_origin_dep/:id_receiver_dep`:
  Handles retrieval, update, and deletion of a specific transfer record using various identifiers.

## Function

transferRouter

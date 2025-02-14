[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/router](../wiki/features.Equipment.router) / equipmentRouter

# Function: equipmentRouter()

> **equipmentRouter**(`equipmentModel`, `departmentModel`): `Router`

Defined in: [src/features/Equipment/router.ts:168](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/router.ts#L168)

Creates and configures an equipment router.

This router defines the API endpoints related to equipment management
and interacts with the EquipmentController to handle the respective
HTTP requests. The routes are configured to handle operations such as
creating equipment, fetching all equipment records, retrieving specific
equipment by ID, updating and deleting equipment, and generating reports
associated with equipment maintenance.

## Parameters

### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

The model instance for accessing and managing equipment data.

### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

The model instance for accessing and managing department data.

## Returns

`Router`

The configured router supporting equipment-related routes.

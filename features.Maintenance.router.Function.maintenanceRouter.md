[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/router](../wiki/features.Maintenance.router) / maintenanceRouter

# Function: maintenanceRouter()

> **maintenanceRouter**(`maintenanceModel`, `technicianModel`, `equipmentModel`): `Router`

Defined in: [src/features/Maintenance/router.ts:228](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/router.ts#L228)

Defines and configures the routes for maintenance-related operations.

## Parameters

### maintenanceModel

[`IMaintenanceModel`](../wiki/Interfaces.IMaintenanceModel.Interface.IMaintenanceModel)

The data model for maintenance operations.

### technicianModel

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

The data model for technician information.

### equipmentModel

[`IEquipmentModel`](../wiki/Interfaces.IEquipmentModel.Interface.IEquipmentModel)

The data model for equipment details.

## Returns

`Router`

An Express router instance configured with maintenance routes.

Routes:
- POST `/` - Creates a new maintenance record.
- GET `/` - Retrieves all maintenance records.
- GET `/equipment-history/report` - Generates a report of equipment maintenance history.
- GET `/:id_technician/:id_equipment/:date` - Retrieves a specific maintenance record based on technician ID, equipment ID, and date.
- PUT `/:id_technician/:id_equipment/:date` - Updates a specific maintenance record.
- DELETE `/:id_technician/:id_equipment/:date` - Deletes a specific maintenance record.

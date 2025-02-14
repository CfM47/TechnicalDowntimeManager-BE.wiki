[Technical Downtime Manager --Backend](../wiki/Home) / [features/Technician/router](../wiki/features.Technician.router) / technicianRouter

# Function: technicianRouter()

> **technicianRouter**(`technicianModel`, `userModel`): `Router`

Defined in: [src/features/Technician/router.ts:183](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Technician/router.ts#L183)

Creates and configures the technician router with the necessary routes.

## Parameters

### technicianModel

[`ITechnicianModel`](../wiki/Interfaces.ITechnicianModel.Interface.ITechnicianModel)

The data model representing technicians.

### userModel

[`IUserModel`](../wiki/Interfaces.IUserModel.Interface.IUserModel)

The data model representing users.

## Returns

`Router`

Configured router for handling technician-related routes.

Routes:
- POST '/' - Creates a new technician.
- GET '/' - Retrieves all technicians.
- GET '/:id/interventions' - Retrieves intervention data for a specific technician.
- GET '/:id/interventions/report' - Generates a report for a technician's interventions.
- GET '/performance' - Retrieves performance data for all technicians.
- GET '/performance/report' - Generates a performance report for all technicians.
- GET '/:id' - Retrieves a specific technician by their ID.
- PUT '/:id' - Updates a specific technician by their ID.
- DELETE '/:id' - Deletes a specific technician by their ID.

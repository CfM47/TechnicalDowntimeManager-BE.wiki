[Technical Downtime Manager --Backend](../wiki/Home) / [router](../wiki/router) / appRouter

# Function: appRouter()

> **appRouter**(`appModels`): `Router`

Defined in: [src/router.ts:46](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/router.ts#L46)

Configures and initializes the main application router with specific route handlers.

This function sets up multiple sub-routers, each associated with a particular
domain or feature of the application (e.g., user management, equipment, transfers,
maintenance, etc.). The function accepts an argument containing various models
and injects them into the corresponding routers to handle database interactions
and business logic.

Routes:
- `/user`: Handles user-related operations by integrating user, technician,
  and department models.
- `/technician`: Handles technician-related operations using technician and
  user models.
- `/equipment`: Manages equipment-related operations with the equipment and
  department models.
- `/rate`: Manages rate-related functionality using rate and user models.
- `/department`: Handles department-based operations with the department model.
- `/transfer`: Manages equipment transfer functionality using transfer, user,
  equipment, and department models.
- `/maintenance`: Handles operations related to maintenance requests using maintenance,
  technician, and equipment models.
- `/downtime`: Manages downtime-related operations with downtime, department,
  equipment, and user models.
- `/auth`: Handles user authentication with the user model.
- `/available-export-formats`: Provides available data export formats as a GET endpoint.

## Parameters

### appModels

[`Models`](../wiki/utils.TypeAlias.Models)

An object containing the application's data models
necessary for initializing route handlers. Each sub-router requires specific
models to execute respective operations.

## Returns

`Router`

An Express.js Router instance with all routes and middleware configured.

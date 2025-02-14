[Technical Downtime Manager --Backend](../wiki/Home) / [features/Department/router](../wiki/features.Department.router) / departmentRouter

# Function: departmentRouter()

> **departmentRouter**(`departmentModel`): `Router`

Defined in: [src/features/Department/router.ts:155](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Department/router.ts#L155)

A factory function for creating a router to handle HTTP requests for the department resource.
The generated router supports CRUD operations such as creating, retrieving all departments,
retrieving a specific department by ID, updating a department, and deleting a department.

## Parameters

### departmentModel

[`IDepartmentModel`](../wiki/Interfaces.IDepartmentModel.Interface.IDepartmentModel)

The data model for the department resource.

## Returns

`Router`

An Express router configured with routes for department resource handling.

[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/types](../wiki/features.Maintenance.types) / MaintenanceType

# Interface: MaintenanceType

Defined in: [src/features/Maintenance/types.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/types.ts#L18)

Represents the details of a maintenance activity.

 MaintenanceType

## Properties

### cost

> **cost**: `number`

Defined in: [src/features/Maintenance/types.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/types.ts#L23)

The total cost associated with the maintenance activity.

***

### date

> **date**: `string`

Defined in: [src/features/Maintenance/types.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/types.ts#L21)

The date when the maintenance activity occurred or is scheduled.

***

### equipment

> **equipment**: [`EquipmentInfo`](../wiki/features.Equipment.types.TypeAlias.EquipmentInfo)

Defined in: [src/features/Maintenance/types.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/types.ts#L20)

Information about the equipment being maintained.

***

### technician

> **technician**: [`TechnicianInfo`](../wiki/features.Technician.types.TypeAlias.TechnicianInfo)

Defined in: [src/features/Maintenance/types.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/types.ts#L19)

Information about the technician performing the maintenance.

***

### type

> **type**: `string`

Defined in: [src/features/Maintenance/types.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/types.ts#L22)

The type or category of the maintenance being performed.

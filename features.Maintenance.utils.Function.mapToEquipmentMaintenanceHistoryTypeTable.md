[Technical Downtime Manager --Backend](../wiki/Home) / [features/Maintenance/utils](../wiki/features.Maintenance.utils) / mapToEquipmentMaintenanceHistoryTypeTable

# Function: mapToEquipmentMaintenanceHistoryTypeTable()

> **mapToEquipmentMaintenanceHistoryTypeTable**(`maintenance`): [`EquipmentMaintenanceHistoryTypeTable`](../wiki/features.Maintenance.types.Interface.EquipmentMaintenanceHistoryTypeTable)

Defined in: [src/features/Maintenance/utils.ts:75](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Maintenance/utils.ts#L75)

Maps a MaintenanceType object to an EquipmentMaintenanceHistoryTypeTable object.

## Parameters

### maintenance

[`MaintenanceType`](../wiki/features.Maintenance.types.Interface.MaintenanceType)

The maintenance object containing details such as technician, type, and date.

## Returns

[`EquipmentMaintenanceHistoryTypeTable`](../wiki/features.Maintenance.types.Interface.EquipmentMaintenanceHistoryTypeTable)

A table object containing mapped maintenance history details.

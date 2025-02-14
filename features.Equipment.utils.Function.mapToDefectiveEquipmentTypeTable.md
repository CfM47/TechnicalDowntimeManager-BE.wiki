[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/utils](../wiki/features.Equipment.utils) / mapToDefectiveEquipmentTypeTable

# Function: mapToDefectiveEquipmentTypeTable()

> **mapToDefectiveEquipmentTypeTable**(`equipment`): [`DefectiveEquipmentTypeTable`](../wiki/features.Equipment.types.Interface.DefectiveEquipmentTypeTable)

Defined in: [src/features/Equipment/utils.ts:90](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/utils.ts#L90)

Converts equipment data with maintenance information into a format compatible with the defective equipment type table.

## Parameters

### equipment

[`EquipmentWithMaintenances`](../wiki/features.Equipment.types.Interface.EquipmentWithMaintenances)

The equipment object containing details about the equipment and its maintenances.

## Returns

[`DefectiveEquipmentTypeTable`](../wiki/features.Equipment.types.Interface.DefectiveEquipmentTypeTable)

An object containing the mapped data for the defective equipment type table.

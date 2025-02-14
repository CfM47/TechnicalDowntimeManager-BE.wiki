[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/types](../wiki/features.Equipment.types) / EquipmentInfo

# Type Alias: EquipmentInfo

> **EquipmentInfo**: `Pick`\<[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType), `"id"` \| `"name"`\>

Defined in: [src/features/Equipment/types.ts:121](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L121)

Represents essential information about a piece of equipment.
The `EquipmentInfo` type is a subset of the `EquipmentType` object, containing only specific properties.

This type includes:
- `id`: The unique identifier for the equipment.
- `name`: The name of the equipment.

Useful for scenarios where only the basic identification properties of the equipment are needed.

[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/types](../wiki/features.Equipment.types) / EquipmentWithMaintenances

# Interface: EquipmentWithMaintenances

Defined in: [src/features/Equipment/types.ts:37](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L37)

Represents equipment details along with its maintenance information.
Extends the `EquipmentType` interface to include additional data specific to maintenance tracking.

This interface is used to combine the general characteristics of the equipment with the
total number of maintenance events associated with it.

## Extends

- [`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType)

## Properties

### acquisition\_date

> **acquisition\_date**: `string`

Defined in: [src/features/Equipment/types.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L27)

#### Inherited from

[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType).[`acquisition_date`](../wiki/features.Equipment.types.Interface.EquipmentType#acquisition_date)

***

### department

> **department**: [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)

Defined in: [src/features/Equipment/types.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L26)

#### Inherited from

[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType).[`department`](../wiki/features.Equipment.types.Interface.EquipmentType#department)

***

### id

> **id**: `string`

Defined in: [src/features/Equipment/types.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L22)

#### Inherited from

[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType).[`id`](../wiki/features.Equipment.types.Interface.EquipmentType#id)

***

### name

> **name**: `string`

Defined in: [src/features/Equipment/types.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L23)

#### Inherited from

[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType).[`name`](../wiki/features.Equipment.types.Interface.EquipmentType#name)

***

### status

> **status**: `string`

Defined in: [src/features/Equipment/types.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L25)

#### Inherited from

[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType).[`status`](../wiki/features.Equipment.types.Interface.EquipmentType#status)

***

### totalMaintenances

> **totalMaintenances**: `number`

Defined in: [src/features/Equipment/types.ts:38](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L38)

***

### type

> **type**: `string`

Defined in: [src/features/Equipment/types.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L24)

#### Inherited from

[`EquipmentType`](../wiki/features.Equipment.types.Interface.EquipmentType).[`type`](../wiki/features.Equipment.types.Interface.EquipmentType#type)

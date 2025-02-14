[Technical Downtime Manager --Backend](../wiki/Home) / [features/Equipment/types](../wiki/features.Equipment.types) / EquipmentType

# Interface: EquipmentType

Defined in: [src/features/Equipment/types.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L21)

Represents the structure and details of an equipment item.

This interface is used to store and manage key information about equipment,
including its identification, name, type, status, associated department,
and acquisition date.

Properties:
- `id`: A unique identifier for the equipment.
- `name`: The name or label of the equipment.
- `type`: The category or classification of the equipment.
- `status`: The current operational state or condition of the equipment.
- `department`: The department or team to which the equipment is assigned.
- `acquisition_date`: The date the equipment was acquired.

## Extended by

- [`EquipmentWithMaintenances`](../wiki/features.Equipment.types.Interface.EquipmentWithMaintenances)

## Properties

### acquisition\_date

> **acquisition\_date**: `string`

Defined in: [src/features/Equipment/types.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L27)

***

### department

> **department**: [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)

Defined in: [src/features/Equipment/types.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L26)

***

### id

> **id**: `string`

Defined in: [src/features/Equipment/types.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L22)

***

### name

> **name**: `string`

Defined in: [src/features/Equipment/types.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L23)

***

### status

> **status**: `string`

Defined in: [src/features/Equipment/types.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L25)

***

### type

> **type**: `string`

Defined in: [src/features/Equipment/types.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Equipment/types.ts#L24)

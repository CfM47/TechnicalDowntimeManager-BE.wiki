[Technical Downtime Manager --Backend](../wiki/Home) / [enums](../wiki/enums) / EquipmentStatuses

# Variable: EquipmentStatuses

> `const` **EquipmentStatuses**: \[`string`, `...string[]`\]

Defined in: [src/enums.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/enums.ts#L27)

EquipmentStatuses is an array of strings representing the status of equipment.
The first element is the default or primary status, and additional elements represent optional statuses.

Default values include:
- 'Operativo': Indicates that the equipment is operational and functioning as intended.
- 'Mantenimiento': Indicates that the equipment is under maintenance and not currently operational.
- 'Baja': Indicates that the equipment is decommissioned or no longer in use.

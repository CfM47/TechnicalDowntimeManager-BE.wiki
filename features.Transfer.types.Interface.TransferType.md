[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/types](../wiki/features.Transfer.types) / TransferType

# Interface: TransferType

Defined in: [src/features/Transfer/types.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L21)

Represents a transfer operation within a system, including details about the sender, receiver, equipment, and status.

 TransferType

## Properties

### date

> **date**: `string`

Defined in: [src/features/Transfer/types.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L25)

The date when the transfer is scheduled or took place, in ISO 8601 format.

***

### equipment

> **equipment**: [`EquipmentInfo`](../wiki/features.Equipment.types.TypeAlias.EquipmentInfo)

Defined in: [src/features/Transfer/types.ts:24](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L24)

Details about the equipment being transferred.

***

### origin\_dep

> **origin\_dep**: [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)

Defined in: [src/features/Transfer/types.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L26)

Details about the department initiating the transfer.

***

### receiver

> **receiver**: [`UserInfo`](../wiki/features.User.types.TypeAlias.UserInfo)

Defined in: [src/features/Transfer/types.ts:23](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L23)

Information about the user receiving the transfer.

***

### receiver\_dep

> **receiver\_dep**: [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)

Defined in: [src/features/Transfer/types.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L27)

Details about the receiving department.

***

### sender

> **sender**: [`UserInfo`](../wiki/features.User.types.TypeAlias.UserInfo)

Defined in: [src/features/Transfer/types.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L22)

Information about the user initiating the transfer.

***

### status

> **status**: `string`

Defined in: [src/features/Transfer/types.ts:28](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L28)

The current status of the transfer (e.g., pending, completed, canceled).

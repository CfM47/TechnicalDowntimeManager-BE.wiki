[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/types](../wiki/features.Downtime.types) / DowntimeType

# Interface: DowntimeType

Defined in: [src/features/Downtime/types.ts:25](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L25)

Represents a downtime reporting structure, which includes information about the sender, receiver,
affected equipment, and other related details.

Interface DowntimeType provides the framework to capture and store data about equipment downtime.

Properties:
- sender: Information about the user reporting the downtime.
- receiver: Information about the user or entity receiving the downtime report.
- equipment: Details of the affected equipment experiencing downtime.
- date: The date when the downtime occurred or was reported.
- dep_receiver: The department of the receiver handling the downtime report.
- status: The current status of the downtime (e.g., pending, resolved).
- cause: The explanation or reason for the downtime occurrence.

## Properties

### cause

> **cause**: `string`

Defined in: [src/features/Downtime/types.ts:32](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L32)

***

### date

> **date**: `string`

Defined in: [src/features/Downtime/types.ts:29](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L29)

***

### dep\_receiver

> **dep\_receiver**: [`DepartmentType`](../wiki/features.Department.types.Interface.DepartmentType)

Defined in: [src/features/Downtime/types.ts:30](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L30)

***

### equipment

> **equipment**: [`EquipmentInfo`](../wiki/features.Equipment.types.TypeAlias.EquipmentInfo)

Defined in: [src/features/Downtime/types.ts:28](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L28)

***

### receiver

> **receiver**: [`UserInfo`](../wiki/features.User.types.TypeAlias.UserInfo)

Defined in: [src/features/Downtime/types.ts:27](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L27)

***

### sender

> **sender**: [`UserInfo`](../wiki/features.User.types.TypeAlias.UserInfo)

Defined in: [src/features/Downtime/types.ts:26](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L26)

***

### status

> **status**: `string`

Defined in: [src/features/Downtime/types.ts:31](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L31)

[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/types](../wiki/features.Transfer.types) / EquipmentTransferRecordTypeTable

# Interface: EquipmentTransferRecordTypeTable

Defined in: [src/features/Transfer/types.ts:92](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L92)

Represents a record of equipment transfer details in a tabular format.

The `EquipmentTransferRecordTypeTable` interface is used to define the structure of data
related to the transfer of equipment between departments. Each property captures specific
details about the transfer process.

Properties:
- `Sender`: The name or identifier of the person or entity sending the equipment.
- `Origin_Department`: The department from which the equipment is being sent.
- `Destiny_Department`: The department to which the equipment is being delivered.
- `Receiver`: The name or identifier of the person or entity receiving the equipment.
- `Date`: The date on which the transfer occurred. It is represented as a string.

## Properties

### Date

> **Date**: `string`

Defined in: [src/features/Transfer/types.ts:97](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L97)

***

### Destiny\_Department

> **Destiny\_Department**: `string`

Defined in: [src/features/Transfer/types.ts:95](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L95)

***

### Origin\_Department

> **Origin\_Department**: `string`

Defined in: [src/features/Transfer/types.ts:94](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L94)

***

### Receiver

> **Receiver**: `string`

Defined in: [src/features/Transfer/types.ts:96](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L96)

***

### Sender

> **Sender**: `string`

Defined in: [src/features/Transfer/types.ts:93](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/types.ts#L93)

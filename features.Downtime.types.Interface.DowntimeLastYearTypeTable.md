[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/types](../wiki/features.Downtime.types) / DowntimeLastYearTypeTable

# Interface: DowntimeLastYearTypeTable

Defined in: [src/features/Downtime/types.ts:93](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L93)

Represents a table structure for downtime data from the last year.
This interface outlines the key properties used to define the
sender, receiver, associated equipment, and destination of the data.

Properties:
- Sender: Identifies the originator of the downtime data.
- Receiver: Identifies the recipient or endpoint for the downtime data.
- Equipment: Specifies the equipment associated with the downtime instance.
- Destiny: Denotes the destination or final target relevant to the data.

## Properties

### Destiny

> **Destiny**: `string`

Defined in: [src/features/Downtime/types.ts:97](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L97)

***

### Equipment

> **Equipment**: `string`

Defined in: [src/features/Downtime/types.ts:96](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L96)

***

### Receiver

> **Receiver**: `string`

Defined in: [src/features/Downtime/types.ts:95](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L95)

***

### Sender

> **Sender**: `string`

Defined in: [src/features/Downtime/types.ts:94](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/types.ts#L94)

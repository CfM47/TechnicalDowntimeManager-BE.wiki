[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/utils](../wiki/features.Transfer.utils) / mapToEquipmentTransferRecordTypeTable

# Function: mapToEquipmentTransferRecordTypeTable()

> **mapToEquipmentTransferRecordTypeTable**(`transfer`): [`EquipmentTransferRecordTypeTable`](../wiki/features.Transfer.types.Interface.EquipmentTransferRecordTypeTable)

Defined in: [src/features/Transfer/utils.ts:105](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/utils.ts#L105)

Maps a TransferType object to an EquipmentTransferRecordTypeTable.

## Parameters

### transfer

[`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)

Object containing transfer details such as sender, origin department, destination department, receiver, and date.

## Returns

[`EquipmentTransferRecordTypeTable`](../wiki/features.Transfer.types.Interface.EquipmentTransferRecordTypeTable)

A structured object that represents the transfer details in the format of an EquipmentTransferRecordTypeTable.

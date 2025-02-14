[Technical Downtime Manager --Backend](../wiki/Home) / [features/Transfer/utils](../wiki/features.Transfer.utils) / mapToDepartmentTransferRecordTypeTable

# Function: mapToDepartmentTransferRecordTypeTable()

> **mapToDepartmentTransferRecordTypeTable**(`transfer`): [`DepartmentTransferRecordTypeTable`](../wiki/features.Transfer.types.Interface.DepartmentTransferRecordTypeTable)

Defined in: [src/features/Transfer/utils.ts:123](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Transfer/utils.ts#L123)

Maps a TransferType object to a DepartmentTransferRecordTypeTable object.

## Parameters

### transfer

[`TransferType`](../wiki/features.Transfer.types.Interface.TransferType)

The transfer object containing details about the sender, receiver, origin department, and equipment.

## Returns

[`DepartmentTransferRecordTypeTable`](../wiki/features.Transfer.types.Interface.DepartmentTransferRecordTypeTable)

A new object formatted as a DepartmentTransferRecordTypeTable with mapped properties.

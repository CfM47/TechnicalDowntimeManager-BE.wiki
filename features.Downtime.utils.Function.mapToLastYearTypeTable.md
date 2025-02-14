[Technical Downtime Manager --Backend](../wiki/Home) / [features/Downtime/utils](../wiki/features.Downtime.utils) / mapToLastYearTypeTable

# Function: mapToLastYearTypeTable()

> **mapToLastYearTypeTable**(`downtime`): [`DowntimeLastYearTypeTable`](../wiki/features.Downtime.types.Interface.DowntimeLastYearTypeTable)

Defined in: [src/features/Downtime/utils.ts:92](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Downtime/utils.ts#L92)

Maps a DowntimeType object to a DowntimeLastYearTypeTable object.

## Parameters

### downtime

[`DowntimeType`](../wiki/features.Downtime.types.Interface.DowntimeType)

The downtime data object containing details such as sender, receiver, equipment, and destination.

## Returns

[`DowntimeLastYearTypeTable`](../wiki/features.Downtime.types.Interface.DowntimeLastYearTypeTable)

A transformed object containing mapped values for last year's downtime type table.

[Technical Downtime Manager --Backend](../wiki/Home) / [enums](../wiki/enums) / DowntimeStatuses

# Variable: DowntimeStatuses

> `const` **DowntimeStatuses**: \[`string`, `...string[]`\]

Defined in: [src/enums.ts:11](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/enums.ts#L11)

DowntimeStatuses is an array that contains a predefined list of status messages
representing the different potential states for a downtime or service interruption.
It includes statuses in Spanish such as 'Pendiente de evaluación' (Pending evaluation),
'Retirado del servicio' (Removed from service), 'Reutilizado' (Reused), and
'Baja Definitiva' (Permanently decommissioned).

The array is structured with a required first status as a string, followed by an
arbitrary number of additional string statuses.

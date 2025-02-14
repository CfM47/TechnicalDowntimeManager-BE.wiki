[Technical Downtime Manager --Backend](../wiki/Home) / [enums](../wiki/enums) / TransferStatuses

# Variable: TransferStatuses

> `const` **TransferStatuses**: \[`string`, `...string[]`\]

Defined in: [src/enums.ts:63](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/enums.ts#L63)

An array of strings representing the various statuses of a transfer process.

TransferStatuses is used to outline the potential states a transfer can hold
during its lifecycle. These statuses provide a clear and consistent way to
track and manage the flow of transfer-related operations.

The available statuses included in the array are:
- "Pendiente": Indicates the transfer is pending and awaiting further actions.
- "Completado": Denotes that the transfer has been successfully completed.
- "Aprobado": Shows that the transfer has been approved.
- "Cancelado": Specifies that the transfer has been canceled.

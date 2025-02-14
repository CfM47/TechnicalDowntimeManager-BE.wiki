[Technical Downtime Manager --Backend](../wiki/Home) / [enums](../wiki/enums) / MaintenanceTypes

# Variable: MaintenanceTypes

> `const` **MaintenanceTypes**: \[`string`, `...string[]`\]

Defined in: [src/enums.ts:85](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/enums.ts#L85)

Represents a tuple that contains predefined maintenance types in the first element
and allows for additional maintenance types as a list of strings.
The first element in the array specifies the core maintenance type.
The additional elements, if provided, allow for extending the predefined list.

This variable is designed to capture various maintenance categories,
both standardized and custom-defined.

Maintenance types commonly used:
- Preventivo (Preventive Maintenance)
- Correctivo (Corrective Maintenance)
- Predictivo (Predictive Maintenance)

[Technical Downtime Manager --Backend](../wiki/Home) / [core/utils](../wiki/core.utils) / ReportData

# Interface: ReportData

Defined in: [src/core/utils.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/utils.ts#L19)

Interface representing the structure of report data.

This interface defines the properties required for the representation
of a report, including its name, headers, and data content.

Properties:
- `reportName`: The name of the report.
- `headers`: An array of string values representing the headers of the report.
- `data`: An array of objects, where each object represents a row in the report.
  The object's keys represent column names, and the values correspond to the cell values.

## Properties

### data

> **data**: `object`[]

Defined in: [src/core/utils.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/utils.ts#L22)

#### Index Signature

\[`key`: `string`\]: `any`

***

### headers

> **headers**: `string`[]

Defined in: [src/core/utils.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/utils.ts#L21)

***

### reportName

> **reportName**: `string`

Defined in: [src/core/utils.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/utils.ts#L20)

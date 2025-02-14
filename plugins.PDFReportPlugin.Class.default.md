[Technical Downtime Manager --Backend](../wiki/Home) / [plugins/PDFReportPlugin](../wiki/plugins.PDFReportPlugin) / default

# Class: default

Defined in: [src/plugins/PDFReportPlugin.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/plugins/PDFReportPlugin.ts#L12)

The `PDFReportPlugin` class implements the `IPlugin` interface and provides functionality
to generate detailed PDF reports from structured report data.
It uses the PDFKit library for PDF generation and supports creating styled tables
and headers within the generated PDF.

## Implements

- [`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin)

## Constructors

### new default()

> **new default**(): [`default`](../wiki/plugins.PDFReportPlugin.Class.default)

#### Returns

[`default`](../wiki/plugins.PDFReportPlugin.Class.default)

## Properties

### name

> **name**: `string` = `'PDFReportPlugin'`

Defined in: [src/plugins/PDFReportPlugin.ts:14](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/plugins/PDFReportPlugin.ts#L14)

#### Inherit Doc

#### Implementation of

[`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin).[`name`](../wiki/core.IPlugin.Interface.IPlugin#name)

***

### version

> **version**: `string` = `'1.0.0'`

Defined in: [src/plugins/PDFReportPlugin.ts:16](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/plugins/PDFReportPlugin.ts#L16)

#### Inherit Doc

#### Implementation of

[`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin).[`version`](../wiki/core.IPlugin.Interface.IPlugin#version)

## Methods

### generate()

> **generate**(`reportData`): `Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

Defined in: [src/plugins/PDFReportPlugin.ts:79](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/plugins/PDFReportPlugin.ts#L79)

Generates a PDF from the given report data

#### Parameters

##### reportData

[`ReportData`](../wiki/core.utils.Interface.ReportData)

Structured report data for PDF generation

#### Returns

`Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

- A promise that resolves to a buffer containing the PDF data

#### Implementation of

[`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin).[`generate`](../wiki/core.IPlugin.Interface.IPlugin#generate)

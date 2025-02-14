[Technical Downtime Manager --Backend](../wiki/Home) / [core/IPlugin](../wiki/core.IPlugin) / IPlugin

# Interface: IPlugin

Defined in: [src/core/IPlugin.ts:8](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/IPlugin.ts#L8)

Interface representing a plugin used for generating reports.

 IPlugin

## Properties

### generate()

> **generate**: (`reportData`) => `Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

Defined in: [src/core/IPlugin.ts:11](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/IPlugin.ts#L11)

#### Parameters

##### reportData

[`ReportData`](../wiki/core.utils.Interface.ReportData)

#### Returns

`Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

***

### name

> **name**: `string`

Defined in: [src/core/IPlugin.ts:9](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/IPlugin.ts#L9)

***

### version

> **version**: `string`

Defined in: [src/core/IPlugin.ts:10](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/IPlugin.ts#L10)

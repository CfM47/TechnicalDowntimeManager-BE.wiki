[Technical Downtime Manager --Backend](../wiki/Home) / [core/utils](../wiki/core.utils) / pickPlugin

# Function: pickPlugin()

> **pickPlugin**(`format`): `Promise`\<`undefined` \| [`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin)\>

Defined in: [src/core/utils.ts:61](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/utils.ts#L61)

Selects and returns a plugin based on the provided format.

## Parameters

### format

`string`

The format based on which the plugin will be selected.

## Returns

`Promise`\<`undefined` \| [`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin)\>

A promise that resolves to the selected plugin if found and enabled, or undefined if no matching plugin is found.

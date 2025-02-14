[Technical Downtime Manager --Backend](../wiki/Home) / [core/utils](../wiki/core.utils) / getPlugin

# Function: getPlugin()

> **getPlugin**(`route`): `Promise`\<`undefined` \| [`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin)\>

Defined in: [src/core/utils.ts:44](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/core/utils.ts#L44)

Loads and initializes a plugin by dynamically importing the module from the provided route.

## Parameters

### route

`string`

The relative path to the plugin module that needs to be imported.

## Returns

`Promise`\<`undefined` \| [`IPlugin`](../wiki/core.IPlugin.Interface.IPlugin)\>

A promise that resolves to an instance of the plugin if successfully loaded, or undefined if an error occurs.

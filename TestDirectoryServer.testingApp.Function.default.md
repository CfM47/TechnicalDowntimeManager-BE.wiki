[Technical Downtime Manager --Backend](../wiki/Home) / [TestDirectoryServer/testingApp](../wiki/TestDirectoryServer.testingApp) / default

# Function: default()

## Call Signature

> **default**(`req`, `res`): `any`

Defined in: [src/TestDirectoryServer/testingApp.ts:6](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/TestDirectoryServer/testingApp.ts#L6)

Express instance itself is a request handler, which could be invoked without
third argument.

### Parameters

#### req

`IncomingMessage` | `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

#### res

`ServerResponse`\<`IncomingMessage`\> | `Response`\<`any`, `Record`\<`string`, `any`\>, `number`\>

### Returns

`any`

## Call Signature

> **default**(`req`, `res`, `next`): `void` \| `Promise`\<`void`\>

Defined in: [src/TestDirectoryServer/testingApp.ts:6](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/TestDirectoryServer/testingApp.ts#L6)

### Parameters

#### req

`Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\>

#### res

`Response`\<`any`, `Record`\<`string`, `any`\>\>

#### next

`NextFunction`

### Returns

`void` \| `Promise`\<`void`\>

[Technical Downtime Manager --Backend](../wiki/Home) / [features/User/types](../wiki/features.User.types) / UserInfo

# Type Alias: UserInfo

> **UserInfo**: `Pick`\<[`UserType`](../wiki/features.User.types.Interface.UserType), `"id"` \| `"name"`\>

Defined in: [src/features/User/types.ts:62](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/User/types.ts#L62)

Represents a subset of the `UserType` object containing specific details about a user.
This type definition includes only the `id` and `name` properties of `UserType`.

Typically used to pass or retrieve lightweight user information where complete user details are not needed.

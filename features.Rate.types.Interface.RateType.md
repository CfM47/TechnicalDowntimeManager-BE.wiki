[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/types](../wiki/features.Rate.types) / RateType

# Interface: RateType

Defined in: [src/features/Rate/types.ts:17](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/types.ts#L17)

Represents a rate type that contains information about a rating given by a user for a technician.

 RateType

## Properties

### comment

> **comment**: `string`

Defined in: [src/features/Rate/types.ts:21](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/types.ts#L21)

A comment or feedback provided by the user as part of the rating.

***

### date

> **date**: `string`

Defined in: [src/features/Rate/types.ts:20](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/types.ts#L20)

The date when the rating was provided in ISO 8601 format.

***

### score

> **score**: `number`

Defined in: [src/features/Rate/types.ts:22](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/types.ts#L22)

The score given as part of the rating, typically expressed as a number.

***

### technician

> **technician**: [`TechnicianInfo`](../wiki/features.Technician.types.TypeAlias.TechnicianInfo)

Defined in: [src/features/Rate/types.ts:18](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/types.ts#L18)

The information about the technician being rated.

***

### user

> **user**: [`UserInfo`](../wiki/features.User.types.TypeAlias.UserInfo)

Defined in: [src/features/Rate/types.ts:19](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/types.ts#L19)

The information about the user who provided the rating.

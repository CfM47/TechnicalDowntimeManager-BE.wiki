[Technical Downtime Manager --Backend](../wiki/Home) / [features/Rate/utils](../wiki/features.Rate.utils) / RateQuery

# Type Alias: RateQuery

> **RateQuery**: `object`

Defined in: [src/features/Rate/utils.ts:35](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/features/Rate/utils.ts#L35)

Represents a query object for rating-related data.

This object is used to store information about a technician's rating,
user details, date of feedback, comments, and the associated score.

Properties:
- id_technician (optional): The unique identifier of the technician being rated.
- id_user (optional): The unique identifier of the user providing the rating.
- date (optional): The date when the rating was submitted, formatted as a string.
- comment (optional): Additional feedback or comments provided by the user.
- score (optional): A numerical score representing the rating provided by the user.

## Type declaration

### comment?

> `optional` **comment**: `string`

### date?

> `optional` **date**: `string`

### id\_technician?

> `optional` **id\_technician**: `string`

### id\_user?

> `optional` **id\_user**: `string`

### score?

> `optional` **score**: `number`

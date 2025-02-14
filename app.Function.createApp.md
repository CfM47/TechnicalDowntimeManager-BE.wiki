[Technical Downtime Manager --Backend](../wiki/Home) / [app](../wiki/app) / createApp

# Function: createApp()

> **createApp**(`appModels`): `Application`

Defined in: [src/app.ts:32](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/app.ts#L32)

A function to create and configure an Express application with predefined middleware, routes, and settings.

## Parameters

### appModels

[`Models`](../wiki/utils.TypeAlias.Models)

The domain models used for configuring the application and its API routes.

## Returns

`Application`

Returns the configured Express application instance.

## Function

## Description

This function initializes an Express application. It sets up JSON parsing, cross-origin resource sharing (CORS),
and disables the "x-powered-by" header for security purposes. Swagger-based API documentation is hosted
under the `/api-docs` route, and application APIs are provided under the `/api` route. The server listens
on a specified port, which defaults to `3000` if not provided through the environment variables.

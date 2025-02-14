[Technical Downtime Manager --Backend](../wiki/Home) / [enums](../wiki/enums) / Roles

# Variable: Roles

> `const` **Roles**: \[`string`, `...string[]`\]

Defined in: [src/enums.ts:100](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/enums.ts#L100)

Represents the possible roles in the system.

The array includes predefined roles that a user can assume. It starts with a primary role
followed by any additional roles that can be defined dynamically.

Default roles included:
- 'Administrador': Represents an administrator role with full permissions in the system.
- 'Técnico': Represents a technical role for users dealing with system maintenance or support.
- 'Jefe de sección': Represents a section leader, overseeing a specific part of the organization.

The list is extensible and additional roles beyond the default can be appended.

[Technical Downtime Manager --Backend](../wiki/Home) / [db/config/db\_connect](../wiki/db.config.db_connect) / db

# Variable: db

> `const` **db**: `NodePgDatabase`\<`Record`\<`string`, `unknown`\>\> & `object`

Defined in: [src/db/config/db\_connect.ts:61](https://github.com/CfM47/TechnicalDowntimeManager-BE/blob/9130281b38409bdd6200a41667915d87d1125275/src/db/config/db_connect.ts#L61)

Represents the active database connection instance, which is accessed
through the singleton instance of the Database class.

This variable provides an interface to interact with the connected
database, allowing operations such as queries, updates, and transactions.

Proper initialization of the `Database` singleton is required before
accessing this variable to ensure a valid connection is established.

[promised-sqlite3](../README.md) › [Globals](../globals.md) › ["PromisedDatabase"](../modules/_promiseddatabase_.md) › [PromisedDatabase](_promiseddatabase_.promiseddatabase.md)

# Class: PromisedDatabase

## Hierarchy

* **PromisedDatabase**

## Index

### Constructors

* [constructor](_promiseddatabase_.promiseddatabase.md#constructor)

### Properties

* [_db](_promiseddatabase_.promiseddatabase.md#private-_db)

### Accessors

* [db](_promiseddatabase_.promiseddatabase.md#db)

### Methods

* [all](_promiseddatabase_.promiseddatabase.md#all)
* [close](_promiseddatabase_.promiseddatabase.md#close)
* [createTable](_promiseddatabase_.promiseddatabase.md#createtable)
* [dropTable](_promiseddatabase_.promiseddatabase.md#droptable)
* [each](_promiseddatabase_.promiseddatabase.md#each)
* [exec](_promiseddatabase_.promiseddatabase.md#exec)
* [get](_promiseddatabase_.promiseddatabase.md#get)
* [open](_promiseddatabase_.promiseddatabase.md#open)
* [run](_promiseddatabase_.promiseddatabase.md#run)

## Constructors

###  constructor

\+ **new PromisedDatabase**(): *[PromisedDatabase](_promiseddatabase_.promiseddatabase.md)*

*Defined in [PromisedDatabase.ts:9](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L9)*

**Returns:** *[PromisedDatabase](_promiseddatabase_.promiseddatabase.md)*

## Properties

### `Private` _db

• **_db**: *Database | undefined*

*Defined in [PromisedDatabase.ts:9](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L9)*

## Accessors

###  db

• **get db**(): *Database | undefined*

*Defined in [PromisedDatabase.ts:16](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L16)*

**Returns:** *Database | undefined*

The wrapped sqlite3.Database object.

## Methods

###  all

▸ **all**(`sql`: string, ...`params`: any[]): *Promise‹any[]›*

*Defined in [PromisedDatabase.ts:103](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L103)*

Execute a sql request. Used for request that return data. (eg `SELECT`).
Return all rows that match the request in a array.

**`see`** [ sqlite3.Database.all](https://github.com/mapbox/node-sqlite3/wiki/API#databaseallsql-param--callback ) for further information.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`sql` | string | The sql request. |
`...params` | any[] | Parameters for the request.  |

**Returns:** *Promise‹any[]›*

___

###  close

▸ **close**(): *Promise‹void›*

*Defined in [PromisedDatabase.ts:39](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L39)*

Close the database.

**`see`** [ sqlite3.Database.close](https://github.com/mapbox/node-sqlite3/wiki/API#databaseclosecallback ) for further information.

**Returns:** *Promise‹void›*

___

###  createTable

▸ **createTable**(`tableName`: string, `ifNotExists`: boolean, ...`cols`: string[]): *Promise‹RunResult‹››*

*Defined in [PromisedDatabase.ts:180](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L180)*

Add a table to the database.
Shortcut for `CREATE TABLE [IF NOT EXISTS] tableName (...)`.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`tableName` | string | name of the table to create. |
`ifNotExists` | boolean | if set to true, add `IF NOT EXISTS` clause to the request. |
`...cols` | string[] | column definitions.  |

**Returns:** *Promise‹RunResult‹››*

___

###  dropTable

▸ **dropTable**(`tableName`: string, `ifExists`: boolean): *Promise‹RunResult‹››*

*Defined in [PromisedDatabase.ts:191](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L191)*

Delete a table from the database.
Shortcut for `DROP TABLE [IF EXISTS] tableName`.

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`tableName` | string | - | name of the table. |
`ifExists` | boolean | false | if set to true, add `IF EXISTS` clause to the request.  |

**Returns:** *Promise‹RunResult‹››*

___

###  each

▸ **each**(`sql`: string, `params`: any, `cb`: function): *Promise‹number›*

*Defined in [PromisedDatabase.ts:127](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L127)*

Execute a sql request. Used for request that return data. (eg `SELECT`).
Execute the callback `cb` for each row.
Return the number of retrieved rows.

**`see`** [ sqlite3.Database.each](https://github.com/mapbox/node-sqlite3/wiki/API#databaseeachsql-param--callback-complete ) for further information.

**Parameters:**

▪ **sql**: *string*

The sql request.

▪ **params**: *any*

Parameters for the request.

▪ **cb**: *function*

A callback that take a row.

▸ (`row`: any): *void*

**Parameters:**

Name | Type |
------ | ------ |
`row` | any |

**Returns:** *Promise‹number›*

___

###  exec

▸ **exec**(`sql`: string): *Promise‹void›*

*Defined in [PromisedDatabase.ts:159](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L159)*

Runs all sql queries in sql argument.

**`see`** [ sqlite3.Database.exec](https://github.com/mapbox/node-sqlite3/wiki/API#databaseexecsql-callback ) for further information.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`sql` | string | sql request.  |

**Returns:** *Promise‹void›*

___

###  get

▸ **get**(`sql`: string, ...`params`: any[]): *Promise‹any›*

*Defined in [PromisedDatabase.ts:81](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L81)*

Execute a sql request. Used for request that return data. (eg `SELECT`).
Return only the first row that match the request.

**`see`** [ sqlite3.Database.get](https://github.com/mapbox/node-sqlite3/wiki/API#databasegetsql-param--callback ) for further information.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`sql` | string | The sql request. |
`...params` | any[] | Parameters for the request.  |

**Returns:** *Promise‹any›*

___

###  open

▸ **open**(`filename`: string, `mode`: number): *Promise‹void›*

*Defined in [PromisedDatabase.ts:24](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L24)*

Instantiate the wrapped sqlite3.Database and open the database.

**`see`** [ sqlite3.Database.open](https://github.com/mapbox/node-sqlite3/wiki/API#new-sqlite3databasefilename-mode-callback ) for further information.

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`filename` | string | - | filename used to instantiate sqlite3.Database. |
`mode` | number | sqlite3.OPEN_CREATE | sqlite3.OPEN_READWRITE | mode used to instantiate sqlite3.Database.  |

**Returns:** *Promise‹void›*

___

###  run

▸ **run**(`sql`: string, ...`params`: any[]): *Promise‹RunResult›*

*Defined in [PromisedDatabase.ts:59](https://github.com/baanloh/promised-sqlite3/blob/c4205ba/src/PromisedDatabase.ts#L59)*

Execute a sql request. Used for request that return nothing (eg `INSERT INTO`, `CREATE TABLE`)

**`see`** [ sqlite3.Database.run](https://github.com/mapbox/node-sqlite3/wiki/API#databaserunsql-param--callback ) for further information.

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`sql` | string | The sql request. |
`...params` | any[] | Parameters for the request.  |

**Returns:** *Promise‹RunResult›*

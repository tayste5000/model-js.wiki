<a name="BaseModel"></a>
## BaseModel
Extensible Model-building class

**Kind**: global class  

* [BaseModel](#BaseModel)
    * [new BaseModel(object, verify, tableName, schema)](#new_BaseModel_new)
    * [.Create(model)](#BaseModel+Create) ⇒ <code>Promise</code>
    * [.Read(query)](#BaseModel+Read) ⇒ <code>Promise</code>
    * [.Update(query, values)](#BaseModel+Update) ⇒ <code>Promise</code>
    * [.Destroy(query)](#BaseModel+Destroy) ⇒ <code>Promise</code>

<a name="new_BaseModel_new"></a>
### new BaseModel(object, verify, tableName, schema)
Associate database adapter, model validation, table name, and schema constraints


| Param | Type | Description |
| --- | --- | --- |
| object | <code>object</code> | containing database interfacing CRUD functions |
| verify | <code>function</code> | schema verification function |
| tableName | <code>string</code> | table name in sql or other database |
| schema | <code>object</code> | schema describing model properties (required, unique, type, pattern, & length) |

<a name="BaseModel+Create"></a>
### baseModel.Create(model) ⇒ <code>Promise</code>
Validate model to schema and insert into database if valid

**Kind**: instance method of <code>[BaseModel](#BaseModel)</code>  
**Returns**: <code>Promise</code> - Promise that resolves with array of database rows  

| Param | Type | Description |
| --- | --- | --- |
| model | <code>object</code> | data for inserting new model instance into database |

<a name="BaseModel+Read"></a>
### baseModel.Read(query) ⇒ <code>Promise</code>
Find models in database matching query

**Kind**: instance method of <code>[BaseModel](#BaseModel)</code>  
**Returns**: <code>Promise</code> - Promise that resolves with array of database rows  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>object</code> | object specifying properties to look for in database |

<a name="BaseModel+Update"></a>
### baseModel.Update(query, values) ⇒ <code>Promise</code>
Update models in database matching query

**Kind**: instance method of <code>[BaseModel](#BaseModel)</code>  
**Returns**: <code>Promise</code> - Promise that resolves with array of database rows  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>object</code> | object specifying properties to look for in database |
| values | <code>object</code> | object specifying fields and values to be updated |

<a name="BaseModel+Destroy"></a>
### baseModel.Destroy(query) ⇒ <code>Promise</code>
Destroy models in database matching query

**Kind**: instance method of <code>[BaseModel](#BaseModel)</code>  
**Returns**: <code>Promise</code> - Promise that resolves with array of database rows  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>object</code> | object specifying properties to look for in database |


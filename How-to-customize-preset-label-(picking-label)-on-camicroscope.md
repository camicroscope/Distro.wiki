### Data Structure for **configuration** collection in mongodb

Collection Name: **configuration** – a collection stores all system configurations.
1. **Fields in configuration collection:**
**config_name (String):** unique name to retrieve the content of a specific configuration. 
**configuration (String, object, array):** the content or data for the current type of configuration.

2. **Example of a document in configuration collection:**
```js
{
config_name:"xxx",
configuration:XXX
}
```
***Notes:*** Currently, there is only one ***preset label***’ document in ***configuration*** collection, which is for preset label (picking list) and has that ***config_name*** is equal to `preset_label`.  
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

The data structure for preset label configuration:
Preset label is a hierarchical structure menu.

Example of configuration document for preset label:
{
config_name: “preset_label”,
configuration: [node, node, node …]
}

Preset_label’s configuration fields consists of no-leaf node and lead node. The data structure of no-leaf node and leaf node is below:

1.**The form of no-leaf node:** 
```js
{
    title: "XXX",
    value: "XXX",
    children: [node, node, node … ] 
}
```
**title: (String/Number):** the text will show up.
**value: (String/Number):** the value can be used for identifying and determination.
**children(array):** the children nodes for the current node. The children could be no-leaf and leaf node.

2. **The form of leaf node:** 
Leaf node:
```js 
{
	title: "XXX",
	value: "XXX",
	color: "#fb8072",
	[checked: true,
	data: { color: "#fb8072", mode: "grid",type: "Lymph",size: 250 }
}
```

**title (String/Number):** the text will show up.
**value (String/Number):** the value can be used for identifying and determination.
**color (String):** the color of the drawer which should be in a form of Hex color. 
**data (json):** use to bind data that can be used for a purpose.
**data.color (String):** the color of the drawer which should be in a form of Hex color.
**data.mode (String):** the value of mode should be in “point”, “free”, “rect”, and ”grid”.
**data.type (String):** the content of an annotation note.
**data.size (optional):** the size of a grid in pixel (only use when the mode is ‘grid’). 

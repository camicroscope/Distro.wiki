### Data Structure for **configuration** collection in mongodb

Collection Name: **configuration** – a collection stores all system configurations.
1. **Fields in configuration collection:** <br>
**config_name (String):** unique name to retrieve the content of a specific configuration. <br>
**configuration (String, object, array):** the content or data for the current type of configuration. <br>

2. **Example of a document in configuration collection:**
```js
{
    config_name:"xxx",
    configuration:XXX
}
```
**Notes:** Currently, there is only one **preset label**’ document in **configuration** collection, which is for preset label (picking list) and has that **config_name** is equal to `preset_label`.  

### The data structure for preset label configuration:
The preset label is a list structure menu. <br>

**Example of configuration document for preset label:**
```js
{
    config_name: "preset_label",
    configuration: [node, node, node …]
}
```

**Preset_label**’s configuration fields consist of **label** nodes as a list. The data structures of **label** node is below:

**The form of label node:** 
```js
{
    id:        "uid",            // the unique identifier fo a label
    type:      "label-name",     // the name of a label
    color:     "#RRGGBB",        // the color of a label when drawing annotation
    mode:      "shape",          // the shape of a label when drawing annotation 
    size:      500,              // [optional] only if `mode` is `grid`, the size of grid in piexl
    key:       "k"               // [optional] shortcut to call this label (ctrl + key)
}
```
|Property| Data Type| Description|
|--------|----------|------------|
|**id**|String|the unique identifier of a label|
|**type**|String/Number|the content of an annotation note|
|**color**|String)|the color of the drawer which should be in a form of Hex color|
|**mode**|String)|the value of mode should be in `point`, `free`, `square`, `rect`, and `grid`|
|**size**|Interger [optional]|the size of a grid in pixel (only use when the mode is `grid`)|
|**key**|A Character [optional]|the shortcut key of a label (ctrl + key). The key property should be number or alphabet('a' to 'z', 0 to 9)|

### Example of a document for preset labels (picking list) on mongodb:
```json
{
	"configuration" : [
		{
			"color" : "#ff6296",
			"mode" : "grid",
			"type" : "Lymph-Positive",
			"size" : 100,
			"key" : "1"
		},
		{
			"color" : "#ff6296",
			"mode" : "point",
			"type" : "Lymph-Positive",
			"key" : "2"
		},
		{
			"color" : "#62ffcb",
			"mode" : "grid",
			"type" : "Lymph-Negative",
			"size" : 100,
			"key" : "3"
		},
		{
			"color" : "#62ffcb",
			"mode" : "point",
			"type" : "Lymph-Negative",
			"key" : "4"
		},
		{
			"color" : "#ffcb62",
			"mode" : "grid",
			"type" : "Neutrophil-Positive",
			"size" : 50,
			"key" : "5"
		},
		{
			"color" : "#6296ff",
			"mode" : "grid",
			"type" : "Neutrophil-Negative",
			"size" : 50,
			"key" : "6"
		},
		{
			"color" : "#ff00d9",
			"mode" : "grid",
			"type" : "Necrosis-Positive",
			"size" : 100,
			"key" : "7"
		},
		{
			"color" : "#ff00d9",
			"mode" : "grid",
			"type" : "Necrosis-Positive",
			"size" : 500,
			"key" : "8"
		},
		{
			"color" : "#00ff26",
			"mode" : "grid",
			"type" : "Necrosis-Negative",
			"size" : 100,
			"key" : "9"
		},
		{
			"color" : "#00ff26",
			"mode" : "grid",
			"type" : "Necrosis-Negative",
			"size" : 500,
			"key" : "0"

		},
		{
			"color" : "#790cff",
			"mode" : "grid",
			"type" : "Tumor-Positive",
			"size" : 100,
			"key" : "b"
		},
		{
			"color" : "#790cff",
			"mode" : "grid",
			"type" : "Tumor-Positive",
			"size" : 300,
			"key" : "c"
		},
		{
			"color" : "#790cff",
			"mode" : "grid",
			"type" : "Tumor-Positive",
			"size" : 1000,
			"key" : "d"
		},
		{
			"color" : "#790cff",
			"mode" : "grid",
			"type" : "Tumor-Positive",
			"size" : 2000,
			"key" : "e"
		},
		{
			"color" : "#92ff0c",
			"mode" : "grid",
			"type" : "Tumor-Negative",
			"size" : 100,
			"key" : "f"	
		},
		{
			"color" : "#92ff0c",
			"mode" : "grid",
			"type" : "Tumor-Negative",
			"size" : 300,
			"key" : "g"
		},
		{
			"color" : "#92ff0c",
			"mode" : "grid",
			"type" : "Tumor-Negative",
			"size" : 1000,
			"key" : "h"	
		},
		{
			"color" : "#92ff0c",
			"mode" : "grid",
			"type" : "Tumor-Negative",
			"size" : 2000,
			"key" : "i"			
		}, {
			"color" : "#8dd3c7",
			"mode" : "free",
			"type" : "Prostate-Benign",
			"key" : "j"
		}, {
			"color" : "#ffffb3",
			"mode" : "free",
			"type" : "Prostate-Gleason3",
			"key" : "k"
		}, {
			"color" : "#bebada",
			"mode" : "free",
			"type" : "Prostate-Gleason4",
			"key" : "l"	
		}, {
			"color" : "#fb8072",
			"mode" : "free",
			"type" : "Prostate-Gleason5",
			"key" : "n"
		}, {
			"color" : "#80b1d3",
			"mode" : "free",
			"type" : "Prostate-CancerNOS",
			"key" : "o"
		}, {
			"color" : "#fdb462",
			"mode" : "free",
			"type" : "NSCLC-Benign",
			"key" : "p"
		}, {
			"color" : "#b3de69",
			"mode" : "free",
			"type" : "NSCLC-SquamousCA",
			"key" : "q"
		}, {
			"color" : "#fccde5",
			"mode" : "free",
			"type" : "NSCLC-AdenoCA(all)",
			"key" : "t"
		}, {
			"color" : "#d9d9d9",
			"mode" : "free",
			"type" : "NSCLC-Acinar",
			"key" : "u"
		}, {
			"color" : "#bc80bd",
			"mode" : "free",
			"type" : "NSCLC-Lapidic",
			"key" : "v"
		}, {
			"color" : "#ccebc5",
			"mode" : "free",
			"type" : "NSCLC-Solid",
			"key" : "w"
		}, {
			"color" : "#ffed6f",
			"mode" : "free",
			"type" : "NSCLC-Papillary",
			"key" : "x"
		}, {
			"color" : "#6a3d9a",
			"mode" : "free",
			"type" : "NSCLC-Micropapillary",
			"key" : "y"
		}
	],
	"config_name" : "preset_label"
}
```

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
The preset label is a hierarchical structure menu. <br>

**Example of configuration document for preset label:**
```js
{
    config_name: "preset_label",
    configuration: [node, node, node …]
}
```

**Preset_label**’s configuration fields consist of **no-leaf** node and **leaf** node. The data structures of no-leaf node and leaf node are below:

1.**The form of no-leaf node:** 
```js
{
    title: "XXX",
    value: "XXX",
    children: [node, node, node … ] 
}
```
**title: (String/Number):** the text will show up.<br>
**value: (String/Number):** the value can be used for identifying and determination.<br>
**children(array):** the children nodes for the current node. The children could be no-leaf and leaf node.<br>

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

**title (String/Number):** the text will show up.<br>
**value (String/Number):** the value can be used for identifying and determination.<br>
**color (String):** the color of the drawer which should be in a form of Hex color.<br>
**data (json):** use to bind data that can be used for a purpose.<br>
**data.color (String):** the color of the drawer which should be in a form of Hex color.<br>
**data.mode (String):** the value of mode should be in `point`, `free`, `rect`, and `grid`.<br>
**data.type (String):** the content of an annotation note.<br>
**data.size (optional):** the size of a grid in pixel (only use when the mode is `grid`).<br> 

### Example of a document for preset labels (picking list) on mongodb:
```js
var configs=[{ 
   config_name:"preset_label",
   configuration:[ 
      { 
         title:"Lymph",
         value:"Lymph",
         children:[ 
            { 
               title:"Positive",
               value:"Positive",
               children:[ 
                  { 
                     title:100,
                     value:100,
                     color:"#ff6296",
                     checked:true,
                     data:{ 
                        color:"#ff6296",
                        mode:"grid",
                        type:"Lymph-Positive",
                        size:100
                     }
                  },
                  { 
                     title:"Point",
                     value:"Point",
                     color:"#ff6296",
                     data:{ 
                        color:"#ff6296",
                        mode:"point",
                        type:"Lymph-Positive"
                     }
                  }
               ]
            },
            { 
               title:"Negative",
               value:"Negative",
               children:[ 
                  { 
                     title:100,
                     value:100,
                     color:"#62ffcb",
                     data:{ 
                        color:"#62ffcb",
                        mode:"grid",
                        type:"Lymph-Negative",
                        size:100
                     }
                  },
                  { 
                     title:"Point",
                     value:"Point",
                     color:"#62ffcb",
                     data:{ 
                        color:"#62ffcb",
                        mode:"point",
                        type:"Lymph-Negative"
                     }
                  }
               ]
            }
         ]
      },
      { 
         title:"Neutrophil",
         value:"Neutrophil",
         children:[ 
            { 
               title:"Positive",
               value:"Positive",
               color:"#ffcb62",
               data:{ 
                  color:"#ffcb62",
                  mode:"grid",
                  type:"Neutrophil-Positive",
                  size:50
               }
            },
            { 
               title:"Negative",
               value:"Negative",
               color:"#6296ff",
               data:{ 
                  color:"#6296ff",
                  mode:"grid",
                  type:"Neutrophil-Negative",
                  size:50
               }
            }
         ]
      },
      { 
         title:"Necrosis",
         value:"Necrosis",
         children:[ 
            { 
               title:"Positive",
               value:"Positive",
               children:[ 
                  { 
                     title:100,
                     value:100,
                     color:"#ff00d9",
                     data:{ 
                        color:"#ff00d9",
                        mode:"grid",
                        type:"Necrosis-Positive",
                        size:100
                     }
                  },
                  { 
                     title:500,
                     value:500,
                     color:"#ff00d9",
                     data:{ 
                        color:"#ff00d9",
                        mode:"grid",
                        type:"Necrosis-Positive",
                        size:500
                     }
                  }
               ]
            },
            { 
               title:"Negative",
               value:"Negative",
               children:[ 
                  { 
                     title:100,
                     value:100,
                     color:"#00ff26",
                     data:{ 
                        color:"#00ff26",
                        mode:"grid",
                        type:"Necrosis-Negative",
                        size:100
                     }
                  },
                  { 
                     title:500,
                     value:500,
                     color:"#00ff26",
                     data:{ 
                        color:"#00ff26",
                        mode:"grid",
                        type:"Necrosis-Negative",
                        size:500
                     }
                  }
               ]
            }
         ]
      },
      { 
         title:"Tumor",
         value:"Tumor",
         children:[ 
            { 
               title:"Positive",
               value:"Positive",
               children:[ 
                  { 
                     title:100,
                     value:100,
                     color:"#790cff",
                     data:{ 
                        color:"#790cff",
                        mode:"grid",
                        type:"Tumor-Positive",
                        size:100
                     }
                  },
                  { 
                     title:300,
                     value:300,
                     color:"#790cff",
                     data:{ 
                        color:"#790cff",
                        mode:"grid",
                        type:"Tumor-Positive",
                        size:300
                     }
                  },
                  { 
                     title:1000,
                     value:1000,
                     color:"#790cff",
                     data:{ 
                        color:"#790cff",
                        mode:"grid",
                        type:"Tumor-Positive",
                        size:1000
                     }
                  },
                  { 
                     title:2000,
                     value:2000,
                     color:"#790cff",
                     data:{ 
                        color:"#790cff",
                        mode:"grid",
                        type:"Tumor-Positive",
                        size:2000
                     }
                  }
               ]
            },
            { 
               title:"Negative",
               value:"Negative",
               children:[ 
                  { 
                     title:100,
                     value:100,
                     color:"#92ff0c",
                     data:{ 
                        color:"#92ff0c",
                        mode:"grid",
                        type:"Tumor-Negative",
                        size:100
                     }
                  },
                  { 
                     title:300,
                     value:300,
                     color:"#92ff0c",
                     data:{ 
                        color:"#92ff0c",
                        mode:"grid",
                        type:"Tumor-Negative",
                        size:300
                     }
                  },
                  { 
                     title:1000,
                     value:1000,
                     color:"#92ff0c",
                     data:{ 
                        color:"#92ff0c",
                        mode:"grid",
                        type:"Tumor-Negative",
                        size:1000
                     }
                  },
                  { 
                     title:2000,
                     value:2000,
                     color:"#92ff0c",
                     data:{ 
                        color:"#92ff0c",
                        mode:"grid",
                        type:"Tumor-Negative",
                        size:2000
                     }
                  }
               ]
            }
         ]
      },
      { 
         title:"Prostate",
         value:"Prostate",
         children:[ 
            { 
               title:"Benign",
               value:"Benign",
               color:"#8dd3c7",
               checked:true,
               data:{ 
                  color:"#8dd3c7",
                  mode:"free",
                  type:"Prostate-Benign"
               }
            },
            { 
               title:"Gleason 3",
               value:"Gleason 3",
               color:"#ffffb3",
               data:{ 
                  color:"#ffffb3",
                  mode:"free",
                  type:"Prostate-Gleason 3"
               }
            },
            { 
               title:"Gleason 4",
               value:"Gleason 4",
               color:"#bebada",
               data:{ 
                  color:"#bebada",
                  mode:"free",
                  type:"Prostate-Gleason 4"
               }
            },
            { 
               title:"Gleason 5",
               value:"Gleason 5",
               color:"#fb8072",
               data:{ 
                  color:"#fb8072",
                  mode:"free",
                  type:"Prostate-Gleason 5"
               }
            },
            { 
               title:"Cancer NOS",
               value:"Cancer NOS",
               color:"#80b1d3",
               data:{ 
                  color:"#80b1d3",
                  mode:"free",
                  type:"Prostate-Cancer NOS"
               }
            }
         ]
      },
      { 
         title:"NSCLC",
         value:"NSCLC",
         children:[ 
            { 
               title:"Benign",
               value:"Benign",
               color:"#fdb462",
               data:{ 
                  color:"#fdb462",
                  mode:"free",
                  type:"NSCLC-Benign"
               }
            },
            { 
               title:"Squamous CA",
               value:"Squamous CA",
               color:"#b3de69",
               data:{ 
                  color:"#b3de69",
                  mode:"free",
                  type:"NSCLC-Squamous CA"
               }
            },
            { 
               title:"Adeno CA (all)",
               value:"Adeno CA (all)",
               color:"#fccde5",
               data:{ 
                  color:"#fccde5",
                  mode:"free",
                  type:"NSCLC-Adeno CA (all)"
               }
            },
            { 
               title:"Acinar",
               value:"Acinar",
               color:"#d9d9d9",
               data:{ 
                  color:"#d9d9d9",
                  mode:"free",
                  type:"NSCLC-Acinar"
               }
            },
            { 
               title:"Lapidic",
               value:"Lapidic",
               color:"#bc80bd",
               data:{ 
                  color:"#bc80bd",
                  mode:"free",
                  type:"NSCLC-Lapidic"
               }
            },
            { 
               title:"Solid",
               value:"Solid",
               color:"#ccebc5",
               data:{ 
                  color:"#ccebc5",
                  mode:"free",
                  type:"NSCLC-Solid"
               }
            },
            { 
               title:"Papillary",
               value:"Papillary",
               color:"#ffed6f",
               data:{ 
                  color:"#ffed6f",
                  mode:"free",
                  type:"NSCLC-Papillary"
               }
            },
            { 
               title:"Micropapillary",
               value:"Micropapillary",
               color:"#6a3d9a",
               data:{ 
                  color:"#6a3d9a",
                  mode:"free",
                  type:"NSCLC-Micropapillary"
               }
            }
         ]
      }
   ]
}]

db.configuration.insertMany(configs)
```

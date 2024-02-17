```json
{
	"texture": {
		"material": "minecraft:item",
		"cmd": {
			"use_cmd": boolean,
			"cmd": int
			}
	},
	"name": "string",       //optional
	"lore": [               //optional
		"String",
		"String",
		...
	],
	"tags": {
                "int": [
                       "tag": int,
                       ...
                       ],
                "boolean": [],
                "byte": [],
                "byteArray": [],
                "double": [],
                "float": [],
                "intArray": [],
                "long": [],
                "longArray": [],
                "short": [],
                "string": []
	},
	"commands": {
		"left_click": "command",
		"right_click": "command"
	},
	"actions_class": "class",           //default: org.super_man2006.custom_item_api.utils.blocks.EmptyCustomItemAction
	"place_block": "plugin/minecraft:item"
}
```
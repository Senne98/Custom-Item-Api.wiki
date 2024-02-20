```json
{
	"texture": {
		"material": "minecraft:item",
		"cmd": int               //optional
	},
	"name": "Mini Message",       //optional
	"lore": [               //optional
		"Mini Message",
		"Mini Message",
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
Put it in the transparent/default block folder depending on what you want

```json
{
	"texture": {
		"material": "minecraft:item",
		"cmd": {
			"use_cmd": boolean,
			"cmd": int
			}
		},
	"placement": {
		"placed_block": "minecraft:block",
		"rotation": "type"
	},
	"commands": {
		"click": "command",
		"place": "command",
		"break": "command"
	}
	"actions_class": "class",             //default: org.super_man2006.custom_item_api.utils.blocks.EmptyCustomBlockAction
	"drop": "plugin/minecraft:item"     
}
```
Put it in the transparent/default block folder depending on what you want

```json
{
	"texture": {
		"material": "minecraft:item"
		"cmd": {
			"use_cmd": boolean
			"cmd": int
			}
		}
	"placement": {
		"placed_block": "minecraft:block"
		"rotation": "type"
	}
	"commands": {
		"click": "command"
		"place": "command"
		"break": "command"
	}
	"actions_class": "class"
	"drop": "plugin/minecraft:item"     //default: EmptyCustomBlockAction
}
```
### Data driven blocks and items
 - [file structure](https://github.com/Senne98/Custom-Item-Api/wiki/file-structure)
 - [items](https://github.com/Senne98/Custom-Item-Api/wiki/item-json)
 - [blocks](https://github.com/Senne98/Custom-Item-Api/wiki/block-json)

### Add blocks and items from a plugin

#### Custom items
You can add a custom item by creating a ```new CustomItem(Material material, NamespacedKey key, Class actions)```.
This will create the custom item if there isn't a custom item with this NamespacedKey. The actions define what should happen when the item is clicked, it's a class that implements ```CustomItemActions```. 
You can change the texture,tags,...
If you want to place a custom block using this item you can add this with CustomItem#setCustomBlock(NamespacedKey)

example:
````java
NamespacedKey itemKey = new NamespacedKey(plugin, "example_item");
CustomItem customItem = new CustomItem(Material.FURNACE, itemKey, Class.forName("org.super_man2006.custom_item_api.utils.blocks.EmptyCustomItemAction"));
customItem.setCustomBlock(blockKey);
customItem.setName(Component.text("Example"));
``````

#### Custom blocks
You can add a custom item by creating a ```new CustomBlock(Material material, NamespacedKey key, Class actions, Material placedBlock)```.
This will create the custom item if there isn't a custom item with this NamespacedKey. The actions define what should happen when the block is placed/broken/clicked on, it's a class that implements ```CustomBlockActions```. 
You can change the texture,tags,...
The block uses an item texture, NOT a block texture. This means that if you set custom model data (cmd) you can change the texture.
If you want to drop a custom item after breaking this block you made with CustomBlock#setDropItem(NamespacedKey)

example:
````java
NamespacedKey blockKey = new NamespacedKey(plugin, "example_block");
CustomBlock customBlock = new CustomBlock(Material.FURNACE, blockKey, Class.forName("org.super_man2006.custom_item_api.utils.blocks.EmptyCustomBlockAction"), Material.STONE);
customBlock.setRotation(CustomBlock.Rotation.AROUND_Y);
``````

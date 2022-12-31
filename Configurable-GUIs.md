# Beggining to use configurable GUIs

## Step 1
Specify your menu configuration section/file to the API.

Its called with 'default table' because you can specify different configuration files for each gui.

```java
public class Test extends JavaPlugin {

	@Override
	public void onEnable() {
		new InventoryAPI(this).init();
		ConfigurableGuiCache.resetCaches(); //not obligatory but recommended at configuration reload methods.
		GuiConfigurationTable.setDefaultConfigurationTable(new GuiConfigurationTable(getConfig()));
	}
}
```

## Step 2
Extend ConfigurableGui class. This class extends the Gui class. You cannot set title and size of configurable guis in constructor. These attributes automatically sets on init. If you want override them, you can use setTitle, setSize methods after super() call.

Second parameter is id of the GUI. This id will be used on configuration sections. If you want to change section name but you don't want to change id of GUI, then override getSectionPath() method.
```java
public class ConfigurableTestGUI extends ConfigurableGui {

	public ConfigurableTestGUI(Player player) {
		super(player, "example-configurable-gui");
	}
}
```

## Step 3
Put icons to your gui. Icons are split into two. Functional and Dysfunctional.

**Dysfunctional icons** are completely configuration file based and independent any extra in-build code. You can add custom dysfunctional icons only using the config. For example, filler items.

**Functional icons** are executable icons. You must program these icons in-build.

**Note:** ObliviateInvs caches serialized itemstacks as itemstack (not as configuration section). Feel relax about using `getIcon()` or `addConfigIcon()` methods very stylish.

### CODE
```java
        @Override
	public void onOpen(InventoryOpenEvent event) {
                # puts all dysfunctional icons
		putDysfunctionalIcons();

                # puts a functional icon which is named "functional-test-icon"
		addConfigIcon("functional-test-icon").onClick(e -> {
			player.sendMessage("You clicked");
		});
	}
```
### CONFIG
```YAML
example-configurable-gui:
  title: 'Custom Title'
  row: 5
  icons:
    filler-item:
      material: BLACK_STAINED_GLASS_PANE
      display-name: '&a'
      slot: 0-8
    functional-test-icon:
      material: DIAMOND_BOOTS
      display-name: '&aGem'
      slot: 4
      enchantments:
        - 'DEPTH_STRIDER:1'
      item-flags:
        #- 'HIDE_ENCHANTS'
        - '*'
```
### MINIMAL CONFIGURATION
You _**must**_ specify sections below to your config file.
```YAML
example-configurable-gui:
  title: 'Custom Title'
  row: 5
  icons:
    functional-test-icon:
      material: DIAMOND_BOOTS
      slot: 4
```

### RESULT
![image](https://user-images.githubusercontent.com/36128276/179426446-958655aa-264f-4198-a6da-484d83522b72.png)

Also you can get dysfunctional icons using:
```java
List<DysfunctionalIcon> = super.getDysfunctionalIcons()
```
`DysfunctionalIcon.class` is very simple fork of `Icon.class`. It does not have extra field or method.


***

## What Are GUI Configuration Tables
GUI Configuration Tables defines your gui config and their section names. For example, imagine that you want to make different configuration files for each gui thennnn you have to make different gui configuration tables for each gui. Also gui configuration files defines section names too.

#### DEFAULT
```yaml
example-configurable-gui:
  title: 'Custom Title'
  row: 5
  icons:
    functional-test-icon:
      material: DIAMOND_BOOTS
      slot: 4
```

```java
new GuiConfigurationTable(myMenuConfig).setMaterialSectionName("type");
```
Changes the 'material' section name to 'type' for GUIs in myMenuConfig.

#### AFTER THE CODE ABOVE
```yaml
example-configurable-gui:
  title: 'Custom Title'
  row: 5
  icons:
    functional-test-icon:
      type: DIAMOND_BOOTS #<----
      slot: 4
```

***

# Manipluating Itemstacks At Intermediate Of Put Process

Sometimes developers need to edit itemstacks before they are added to the GUI. For example you may want to apply skin to player heads.

Example:
```java
addConfigIcon("any-icon", item -> {
    if (!(item.hasItemMeta() && item.getItemMeta() instanceof SkullMeta meta)) return item;
    meta.setOwningPlayer(Bukkit.getOfflinePlayer(player.getUniqueId()));
    item.setItemMeta(meta);
    return item;
}).onClick(e -> {
    //handle click event
});
```

# Manual Deserializing ItemStacks

Sometimes you may need deserialize itemstacks manually. obliviate-invs uses `mc.obliviate.inventory.configurable.util.ItemStackSerializer.class` to deserializing. 

## Deserializing YAML Configuration To Item
```java
ItemStack item = ItemStackSerializer.deserializeItemStack(section, guiConfigurationTable);
```
This method deserialize a configuration as an itemstack. This method parses item type, name, lore, amount, durability, enchantment, item flags, custom model data and unbreakability. However, this method does not parse placeholders because this type of itemstack must be raw to caching itemstacks and applying placeholders at runtime.

## Placeholder Appling
```java
PlaceholderUtil placeholderUtil = new PlaceholderUtil().add("{any_placeholder}", textValueOfThePlaceholder);
ItemStackSerializer.applyPlaceholdersToItemStack(item, placeholderUtil);
```

## Serializing An Item To YAML Configuration

```yaml
example-root-section:
  item:
```
`section` variable defines `example-root-section.item`.

```java
ItemStackSerializer.serializeItemStack(item, section);
```

#### AFTER THE CODE ABOVE
```yaml
example-root-section:
  item:
    material: STONE
    display-name: 'a stone'
```

### Serializing Complex Item Datas
Some item stacks has complex metadatas. For example; potions, banners, fireworks, enchanted books, written books and skulls. ItemStack Serializer of obliviate-invs is not designed for these metadatas but it do a favor for developers. The serializer calls Bukkit's own serializer methods.

```yaml
item1:
  material: DIAMOND_CHESTPLATE
item2:
  bukkit-serializing: true
  item:
    ==: org.bukkit.inventory.ItemStack
    type: ENCHANTED_BOOK
    meta:
      ==: ItemMeta
      meta-type: ENCHANTED
      stored-enchants:
        PROTECTION_PROJECTILE: 4
```
- **item1** is a simple diamond chestplate. It doesn't have any metadata.
- **item2** is an enchanted book. Enchantment books has custom nbts for storing enchantments. So, serializer called Bukkit's serializer.


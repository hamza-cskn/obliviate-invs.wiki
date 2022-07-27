Sometimes you may need deserialize itemstacks manually. obliviate-invs uses `mc.obliviate.inventory.configurable.util.ItemStackSerializer.class` to deserializing. 

## Deserializing
```java
ItemStack item = ItemStackSerializer.deserializeItemStack(section, guiConfigurationTable);
```
This method deserialize a configuration as a itemstack. This method parses item type, name, lore, amount, durability, enchantment, item flags, custom model data and unbreakability. However, this method does not parse placeholders because this type of itemstack must be raw to caching itemstacks and applying placeholders at runtime.

## Placeholder Appling
```java
PlaceholderUtil placeholderUtil = new PlaceholderUtil().add("{any_placeholder}", textValueOfThePlaceholder);
ItemStackSerializer.applyPlaceholdersToItemStack(item, placeholderUtil);
```

## Serializing
obliviate-invs cannot serialize itemstacks.
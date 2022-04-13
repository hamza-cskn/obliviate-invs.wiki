Icons are all itemstacks shown on GUI.

### Creating icon

```java
Icon icon = new Icon(new ItemStack(Material.STONE));
//or
Icon icon = new Icon(Material.STONE);
```

### Editing Icon Item Stack

```java
icon.setName("");

icon.setLore(stringArrayList);
//or
icon.setLore("1st line", "2nd line");

icon.appendLore("3th line");
icon.insertLore(0, "0th line");

icon.setAmount(64);

icon.hideFlags(ItemFlag.HIDE_ENCHANTS);
//or all flags
icon.hideFlags();

icon.enchant(Enchantment.ARROW_DAMAGE); //supports enchanted book enchantments
//or
icon.enchant(Enchantment.ARROW_DAMAGE, 2); 
//or
icon.enchant(enchantmentsMap);
		
icon.setDamage(10);
```

### Listening Icon Actions

```java

icon.onClick(event -> {})

icon.onDrag(event ->{})

```

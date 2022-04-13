## What is Advanced Slots
Remember Enchantment Table's gui.

![image](https://user-images.githubusercontent.com/36128276/162952857-fa8ed5d8-7f32-4b2a-994b-9674acabaf58.png)

As you know, Minecraft checks these slots when you put an item there. For example, if you put a stone to the lapis lazuli slot Minecraft will prevent it.
I called these slots 'Advanced Slots'. ObliviateInvs introduces this feature on other GUIs. It can simulate a 1:1 replica of Minecraft inventory click mechanics. Also, her mind doesn't confuse when we register multiple slots.

- Slot icon can be from all items (barrier, air etc...)
- Imitates all click types
- Calls onPut() and onPickup() events.

You can make Hypixel Skyblock's gui system.

![advslots](https://user-images.githubusercontent.com/36128276/162962990-fd926a92-b410-4986-a8b4-76f300ed47b6.gif)


![advslots](https://user-images.githubusercontent.com/36128276/151204354-dc9f279a-dc6c-48bb-b41d-5dac4479afdd.gif)




## How to use

## Example Code

```java
public class TestGUI extends GUI {

	public TestGUI(Player player) {
		super(player, "test-gui", "Test Title", 6);
	}


	@Override
	public void onOpen(InventoryOpenEvent event) {
		fillGui(new ItemStack(Material.BLACK_STAINED_GLASS_PANE));

		// FIRST ADVANCED SLOT

		AdvancedSlot advancedSlot1 = addAdvancedIcon(14, new Icon(Material.BARRIER));

		advancedSlot1.onPreClick((e, item) -> {
			if (!item.getType().equals(Material.LAPIS_LAZULI)) {
				player.sendMessage("You cannot put items here except lapis lazuli.");
				return true;
			}
			return false;
		}).onPut(e -> {
			assert e != null; // Naturally e is NotNull. But we triggered here from line 49.
			assert e.getCurrentItem() != null;
			enchantItem();
		});

		// SECOND ADVANCED SLOT

		AdvancedSlot advancedSlot2 = addAdvancedIcon(12, new Icon(Material.BARRIER));

		advancedSlot2.onPut(e -> {
			enchantItem();
		});


	}

	/**
	 * Purpose of this method,
	 * remove one lapis from the 2. slot -if exist-
	 * enchant item on 1. slot
	 */
	private void enchantItem() {
		final Inventory inventory = getInventory();

		//get item on lapis lazuli slot
		ItemStack itemOnSlot14 = inventory.getItem(14);
		if (!itemOnSlot14.getType().equals(Material.LAPIS_LAZULI)) return;

		//remove 1 lapis lazuli
		itemOnSlot14.setAmount(itemOnSlot14.getAmount() - 1);
		getInventory().setItem(14, itemOnSlot14); // Modifies the item with Bukkit's code.

		//enchant item
		ItemStack itemOnSlot12 = inventory.getItem(12);
		itemOnSlot12.addEnchantment(Enchantment.DURABILITY, 3);

		getInventory().setItem(12, itemOnSlot12); // Modifies the item with Bukkit's code.

	}
}
```

### Code Testing
![advslots2](https://user-images.githubusercontent.com/36128276/163208718-fdfb7426-3409-4fa5-8620-911cbcd1f3ad.gif)








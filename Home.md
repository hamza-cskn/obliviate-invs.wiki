Welcome to the ObliviateInvs wiki!

# Beggining to using ObliviateInvs

### Step 1
Define and initalize the inventory API.

```java
public class Test extends JavaPlugin {

	private final InventoryAPI inventoryAPI = new InventoryAPI(this);

	@Override
	public void onEnable() {
		inventoryAPI.init();
	}

}
```

### Step 2
Create your GUI class.

```java
public class TestGUI extends GUI {
	
	public TestGUI(Player player) {
		               //id      //title     //row
		super(player, "test-gui", "Test Title", 3);
	}

        @Override
	public void onOpen(InventoryOpenEvent event) {
                       //slot
		addItem(0, new Icon(Material.STONE)));
	}
}
```

### Step 3
Open your GUI to player.

```java
new TestGUI(player).open();
```

You've completed basic pieces! Visit other wiki pages.

## Icon Usage
https://github.com/Obliviated/ObliviateInvs/wiki/Icons

## Advanced Slots
https://github.com/Obliviated/ObliviateInvs/wiki/Advanced-Slots

## Pagination
https://github.com/Obliviated/ObliviateInvs/wiki/Pagination

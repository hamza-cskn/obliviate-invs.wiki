Welcome to the ObliviateInvs wiki!

# Beggining to using ObliviateInvs

### Step 1
Initalize the inventory API.

```java
public class Test extends JavaPlugin {

	@Override
	public void onEnable() {
		new InventoryAPI(this).init();
	}

}
```

### Step 2
Create your GUI class.

```java
public class TestGui extends Gui {
	
	public TestGui(Player player) {
		super(player, "test-gui", "Test Title", 3);
		     //player, id, title, row
	}

        @Override
	public void onOpen(InventoryOpenEvent event) {
		addItem(0, new Icon(Material.STONE)));
		       //slot
	}
}
```

### Step 3
Open your GUI to player.

```java
new TestGui(player).open();
```

You've completed basic pieces! Visit other wiki pages.

## Icon Usage
https://github.com/Obliviated/ObliviateInvs/wiki/Icons

## Advanced Slots
https://github.com/Obliviated/ObliviateInvs/wiki/Advanced-Slots

## Pagination
https://github.com/Obliviated/ObliviateInvs/wiki/Pagination

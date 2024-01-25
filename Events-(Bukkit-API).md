ObliviateInvs also triggers [Bukkit Events](https://bukkit.fandom.com/wiki/Event_API_Reference). Here is why you may want to use these events:
* To handle all GUIs.
* To make your codes independent.
* To use events that have maximum priority.
* To cancel some normally uncancellable operations.


## List of events

### [GuiPreClickEvent](https://github.com/hamza-cskn/obliviate-invs/blob/master/core/src/main/java/mc/obliviate/inventory/event/GuiPreClickEvent.java)
**Trigger:** When any player clicks on any slot of any GUI.

**Cancellable:** True

### [GuiPreDragEvent](https://github.com/hamza-cskn/obliviate-invs/blob/master/core/src/main/java/mc/obliviate/inventory/event/GuiPreDragEvent.java)
**Trigger:** When any player drags any item at any slot of any GUI.

**Cancellable:** True

### [GuiPreOpenEvent](https://github.com/hamza-cskn/obliviate-invs/blob/master/core/src/main/java/mc/obliviate/inventory/event/GuiPreOpenEvent.java)
**Trigger:** When any gui opened.

**Cancellable:** True

### [GuiPreCloseEvent](https://github.com/hamza-cskn/obliviate-invs/blob/master/core/src/main/java/mc/obliviate/inventory/event/GuiPreCloseEvent.java)
**Trigger:** When any GUI is closed.

**Cancellable:** False

### [FakeInventoryCloseEvent](https://github.com/hamza-cskn/obliviate-invs/blob/master/core/src/main/java/mc/obliviate/inventory/event/customclosevent/FakeInventoryCloseEvent.java)

**Trigger:** When an inventory is opened and overridden by another inventory, the event will be triggered for the old one.

**Cancellable:** False

Overrided inventories do not trigger inventory close events in old versions. This bug creates issues in some mechanisms (scheduler problems). The obliviate-invs automatically fixes that bug. In modern versions, the natural inventory close event works properly.

## Usage
```java
@EventHandler
public void onClick(final GuiPreClickEvent event) {
    event.setCancelled(false); // before deploying that code to your plugin, ensure you hate your life.
}
```
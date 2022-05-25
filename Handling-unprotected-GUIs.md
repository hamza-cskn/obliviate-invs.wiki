### What should we do if we want to make unprotected a slot?

![powercell](https://user-images.githubusercontent.com/36128276/170170207-716fea9d-57b1-407a-bd21-1d364ca19934.gif)

*from ultimate claims*

## Making an icon unprotected
Listen icon and uncancel event.

```java
new Icon().onClick(e -> {
    e.setCancelled(true);
})
```

## Disabling protections of all slots
The onClick() event returns 'should slot be protected'. If it returns false, ObliviateInvs does not cancel click event. Also Icon click event triggering after this check. So you can override from icon click event.
```java
        @Override
	public boolean onClick(InventoryClickEvent e) {
		return false;
	}
        public void anyMethod() {
             new Icon(Material.STONE).onClick(e -> {e.setCancelled(true)}) //always icon click event triggers finally. so you cannot pickup this stone.
}
```
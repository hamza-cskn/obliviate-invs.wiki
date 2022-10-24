# Pagination

All GUI objects should have special pagination manager.

## How to use

### Define Pagination Manager of the GUI
```java
private final PaginationManager pagination = new PaginationManager(this);

public class TestGUI extends GUI {
}
```
### Registering Page Slots
```java
this.pagination.registerItemSlots(10, 11, 12, 13, 14, 15);
//or
this.pagination.registerSlotsBetween(10, 15);

this.pagination.getSlots();
```

### Registering Icons
You must add all icons for all pages.

```java
for (Material material : Material.values()) {
	this.pagination.addItem(new Icon(material));
}
```

### Show
```java
this.pagination.update(); // puts page icons
		
this.pagination.goFirstPage(); // sets page to 0
this.pagination.goLastPage(); // sets page to last page
this.pagination.isFirstPage();
this.pagination.isLastPage();
this.pagination.goNextPage(); // sets page to page+1 
this.pagination.goPreviousPage(); // sets page to page-1
this.pagination.setPage(3); // sets page to 3
this.pagination.getPage();
this.pagination.getLastPage();
this.pagination.getItems();
```


![sa](https://user-images.githubusercontent.com/36128276/151204704-cd2ba642-e3d1-4810-bece-38a40dc26ee1.gif)

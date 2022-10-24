# Pagination

All GUI objects should have special pagination manager.

## How to use

### Registering Page Slots
```java

PaginationManager pagination = new PaginationManager(this);

pagination.registerItemSlots(10, 11, 12, 13, 14, 15);
//or
pagination.registerSlotsBetween(10, 15);

pagination.getSlots();
```

### Registering Icons
You must add all icons for all pages.

```java
for (Material material : Material.values()) {
	getPagination().addItem(new Icon(material));
}
```

### Show
```java
getPagination().update(); // puts page icons
		
getPagination().goFirstPage(); // sets page to 0
getPagination().goLastPage(); // sets page to last page
getPagination().isFirstPage();
getPagination().isLastPage();
getPagination().goNextPage(); // sets page to page+1 
getPagination().goPreviousPage(); // sets page to page-1
getPagination().setPage(3); // sets page to 3
getPagination().getPage();
getPagination().getLastPage();
getPagination().getItems();
```


![sa](https://user-images.githubusercontent.com/36128276/151204704-cd2ba642-e3d1-4810-bece-38a40dc26ee1.gif)

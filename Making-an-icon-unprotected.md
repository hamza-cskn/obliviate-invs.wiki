### What should we do if we want to make unprotected a slot?

![powercell](https://user-images.githubusercontent.com/36128276/170170207-716fea9d-57b1-407a-bd21-1d364ca19934.gif)

*from ultimate claims*

## Solution
Listen icon and uncancel event.

```java
new Icon().onClick(e -> {
    e.setCancelled(true);
})
```

completely stable with ObliviateInvs.

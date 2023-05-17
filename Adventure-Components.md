# Adventure Components
obliviate-invs supports components since 4.1.12. So it does not designed for components. So you should use a proxy class to use them. The class is [ComponentIcon](https://github.com/hamza-cskn/obliviate-invs/blob/master/core/src/main/java/mc/obliviate/inventory/ComponentIcon.java). It is comes from Core module.

## Converting Icon to ComponentIcon
ComponentIcon has a static method to convert icon into component icon:
`ComponentIcon.fromIcon(new Icon(Material.STONE))`
However, Icon class have a easy-to-use method to do it.
`ComponentIcon compIcon = new Icon(Material.STONE).toComp()`

## Converting ComponentIcon to Icon
If you know proxy-pattern, you know that each ComponentIcon actually contains an Icon object inside. So, you can easily access it using:
`compIcon.toIcon()`

## Difference between Icon & ComponentIcon
ComponentIcon and Icon has completely same methods such as `setAmount`,`setDurability`,`hideFlags`, etc.

ComponentIcon does not have a setLore,appendLore,insertLore,setName methods **that need a string parameter**. ComponentIcon only uses components.
Icon does not have a setLore,appendLore,insertLore,setName methods **that need a component parameter**. Icon only uses strings.
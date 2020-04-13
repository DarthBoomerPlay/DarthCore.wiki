# DMaterial
This utility helps to work with materials.
Version Support: 1.8 - 1.15.1

```java

public Material parseMaterial() // get Material
public ItemStack parseItem() // get ItemStack

public static DMaterial requestDMaterial(String name, byte data) // get material by name and data

public static DMaterial fromString(String key) // from string

//
// Example of usage:
//

player.getInventory().addItem(DMaterial.KELP.parseMaterial());

```
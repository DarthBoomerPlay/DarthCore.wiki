# InventoryManager
This utility will help create menus, etc.\
Version Support: 1.8 - 1.15.1

```java

// Functions:
void setTitle(String title) // set inventory title
void setRows(int rows) // set inventory rows
void setSize(int size) // set inventory size(slots)

void setItem(int slot, ItemStack itemStack, Clickable<Player> clickable) // set item to inventory
void setItem(int slot, ItemStack itemStack) // set item to inventory (without Click Action)

void clear() // clear ALL ivnentory

void openInventory(Player player) // open inventory to player
void updateInventory(Player player) // update inventory

//
// Example to usage (1 method):
//
DCore.getInventoryManager().createInventory("testInventory", "Test Inventory", 3, inventory -> {
      inventory.setItem(1, ItemUtil.getItemStack(Material.STONE), player -> {
            player.sendMessage("Stone");
      });
      inventory.openInventory(player);
});

//
// Example to usage (2 method, new class):
//
public class testInventory extends DarthInventory {
	public testInventory (Player p) {
             super("testInventory", 3);
             generateInventory(p);
             onOpen(p);
	}

        public void generateInventory(Player p) {
             setItem(2, ItemUtil.getItemStack(Material.STONE), player -> {
                          player.sendMessage("Stone");
             });
        }

        public void onOpen(Player p) { this.openInventory(p); }
	
	public void onClose(Player p) { }
}

```
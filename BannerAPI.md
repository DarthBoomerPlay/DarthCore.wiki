# BannerAPI
This utility helps to work with banners.\
Version Support: 1.8 - 1.15.1

```java

public void addPattern(BannerPattern pattern) // add pattern
public void addPattern(BannerPattern pattern, int index)

public void setColor(DyeColor color) // set color
public DyeColor getColor() // get color

public void removePattern() // remove pattern
public void removePattern(int layer)

public ItemStack build() // get from the banner itemstack

//
// Example of usage:
//

BannerAPI banner = new BannerAPI(DyeColor.ORANGE);

BannerPattern pattern = new BannerPattern(PatternType.BRICKS, DyeColor.WHITE);
banner.addPattern(pattern);

ItemStack item = banner.build();

```
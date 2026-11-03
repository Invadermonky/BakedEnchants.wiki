# Baked Enchants
## Crafttweaker

> [!NOTE]
> Due to a limitation in Crafttweaker, Baked Enchants ***DOES NOT*** support script reloading.

### Adding Crafting Table Recipes
> [!IMPORTANT]
> Due to a limitation in Crafttweaker's crafting table recipe implementation, recipes for items with baked enchants cannot be added with the normal `recipes.addShaped()` and `recipes.addShapeless()`. 
>
> This only applies to modified crafting table recipes. Modded recipes and default crafting table recipes should work normally.


Baked Enchants includes several simple methods for adding crafting table recipes for baked items.

#### Shaped Recipes
```zenscript
//mods.bakedenchants.BakedEnchants.addShapedRecipe(String recipeName, IItemStack output, IIngredient[][] inputs)
mods.bakedenchants.BakedEnchants.addShapedRecipe("test_shaped", <minecraft:golden_shovel>, [[<ore:stickWood>],[<ore:ingotGold>],[<ore:stickWood>]]);

//mods.bakedenchants.BakedEnchants.addShapedRecipe(IItemStack output, IIngredient[][] inputs)
mods.bakedenchants.BakedEnchants.addShapedRecipe(<minecraft:golden_shovel>, [[<ore:stickWood>],[<ore:ingotGold>],[<ore:stickWood>]]);
```
#### Shapeless Recipes
```zenscript
//mods.bakedenchants.BakedEnchants.addShapelessRecipe(String recipeName, IItemStack output, IIngredient[] inputs)
mods.bakedenchants.BakedEnchants.addShapelessRecipe("test_shapeless", <minecraft:golden_shovel>, [<ore:stickWood>,<ore:ingotGold>,<ore:stickWood>]);

//mods.bakedenchants.BakedEnchants.addShapelessRecipe(IItemStack output, IIngredient[] inputs)
mods.bakedenchants.BakedEnchants.addShapelessRecipe(<minecraft:golden_shovel>, [<ore:stickWood>,<ore:ingotGold>,<ore:stickWood>]);
```

### Adding Baked Enchants
```zenscript
//mods.bakedenchants.BakedEnchants.add(IItemStack, IEnchantment...)
mods.bakedenchants.BakedEnchants.addBakedEnchantment(<minecraft:iron_sword:*>, <enchantment:minecraft:sharpness>.makeEnchantment(5));
mods.bakedenchants.BakedEnchants.addBakedEnchantment(<minecraft:iron_sword:*>, <enchantment:minecraft:sharpness>.makeEnchantment(5), <enchantment:minecraft:unbreaking>.makeEnchantment(2));
```

### Removing Baked Enchants
```zenscript
//mods.bakedenchants.BakedEnchants.remove(IItemStack)
mods.bakedenchants.BakedEnchants.remove(<minecraft:golden_pickaxe:*>);

//Remove all default baked enchantment items
//mods.bakedenchants.BakedEnchants.removeAll()
mods.bakedenchants.BakedEnchants.removeAll();
```

---

## GroovyScript

### Adding Baked Enchants
```groovy
//mods.bakedenchants.BakedEnchants.add(ItemStack, Enchantment, int)
mods.bakedenchants.BakedEnchants.add(item('minecraft:iron_sword:*'), enchantment('minecraft:sharpness'), 5)

//Add multiple baked enchantments to an item
//mods.bakedenchants.BakedEnchants.add(ItemStack, Map<Enchantment, Integer>)
mods.bakedenchants.BakedEnchants.add(item('minecraft:iron_sword:*'), [
        (enchantment('minecraft:looting')): 2,
        (enchantment('minecraft:sharpness')): 5
])
```

### Removing Baked Enchants
```groovy
//Remove all baked enchants from an item
//mods.bakedenchants.BakedEnchants.remove(ItemStack)
mods.bakedenchants.BakedEnchants.remove(item('minecraft:golden_pickaxe:*'))

//Remove all default baked enchantment items
mods.bakedenchants.BakedEnchants.removeAll()
```

## IngredientManager
```
import mods.questtweaker.IngredientManager;
```
Register a new IIngredient to use with this mod's [IIngredient Filter](ItemFilters):
```
IngredientManager.addIngredient(String ingredientID, IIngredient ingredient);
```
Notes:  
- If 'consume items' is set to true, nothing will be given back, even if the item can give back in crafting recipes.  
- If an IItemStack has a size, the item needs to reach the size to be considered valid. But the size isn't shown in 'Valid Items' screen.  

Example:
```
import mods.questtweaker.IngredientManager;

// The book needs to have "111" at its first page
IngredientManager.addIngredient("ingredient1",<minecraft:writable_book>.withTag({pages: ["111"]}));

// FluidStacks are 1mB at default
IngredientManager.addIngredient("water",<liquid:water>);

// The FluidStack needs to be in one container, so 2 buckets of water isn't valid for this
IngredientManager.addIngredient("water_1k",<liquid:water>*2000);

// The gold ore needs a stacksize of at least 32, but not shown in 'Valid Items'. Set count in the task is recommended over this.
IngredientManager.addIngredient("ingredient2",<ore:oreGold>*32);
```

Added in v1.2.0  
## IngredientManager
```
import mods.questtweaker.IngredientManager;
```
Register a new IIngredient to use with this mod's [IIngredient Filter](ItemFilters):
```
IngredientManager.addIngredient(String ingredientID, IIngredient ingredient);
```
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
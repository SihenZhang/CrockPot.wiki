# Crock Pot Cooking Recipe
```javascript
event.recipes.crockpot.crockPotCooking(output, priority, cookingtime, potlevel)
event.recipes.crockpot.crockPotCooking(output, priority, weight, cookingtime, potlevel)
event.recipes.crockpot.crockPotCooking(output, priority, weight, cookingtime, potlevel).requirement(object)
event.recipes.crockpot.crockPotCooking(output, priority, weight, cookingtime, potlevel)
    .requirementCategoryMax(string, float)
    .requirementCategoryMaxExclusive(string, float)
    .requirementCategoryMin(string, float)
    .requirementCategoryMinExclusive(string, float)
    .requirementCombinationAnd(object, object)
    .requirementCombinationOr(object, object)
    .requirementMustContainIngredient(ingredient, int)
    .requirementMustContainIngredientLessThan(ingredient, int)
```
Here are some examples.

**Note: Only items has Food Values can be put into Crock Pot. So if you want to use other items as ingredient, you should define Food Values for them first.**
```javascript
event.recipes.crockpot.crockPotCooking("3x minecraft:diamond", 100, 1200, 2)
    .requirement({ type: "must_contain_ingredient", ingredient: { tag: "forge:ores/diamond" }, quantity: 2 })
    .requirement({ type: "category_min", category: "INEDIBLE", min: 3 })
event.recipes.crockpot.crockPotCooking("minecraft:grass_block", 50, 1, 200, 0)
    .requirementMustContainIngredient("minecraft:dirt", 2)
    .requirementCombinationOr(
        { type: "category_min_exclusive", category: "VEGGIE", min: 0 },
        { type: "category_min_exclusive", category: "FRUIT", min: 0 }
    )
```
![Diamond](https://user-images.githubusercontent.com/20498895/144433432-dcff785c-01f5-4da8-a42b-9390fba9511c.png)
![Grass Block](https://user-images.githubusercontent.com/20498895/144433422-5d91291d-c9f1-4705-a1ec-599aeb292243.png)

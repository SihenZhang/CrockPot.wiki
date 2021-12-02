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

# Food Values Definition
```javascript
event.recipes.crockpot.foodValues(foodValues, isTag, ...id)
event.recipes.crockpot.foodValues(foodValues, isTag, ...id).define(string)
```

Here are some examples.

**Note: Food values have a priority, specifically the more 'detailed' the description of a food value, the higher the priority. For example, the item type will always have the highest priority and the priority of the tag type will depend on the number of "/"s in the tag, the more "/"s the higher the priority.**

```javascript
event.recipes.crockpot.foodValues({VEGGIE: 0.5, INEDIBLE: 1.0}, false, "minecraft:dirt", "minecraft:mycelium")
event.recipes.crockpot.foodValues({INEDIBLE: 1.0}, true, "forge:ores/iron").define("forge:ores/gold").define("#forge:ores/diamond")
```

![Dirt](https://user-images.githubusercontent.com/20498895/144442227-5fae4b77-a7f6-4515-b639-81d33ee43888.png)

![Mycelium](https://user-images.githubusercontent.com/20498895/144442217-fac49a1f-874f-4842-bef4-9e81efdb2549.png)

![Iron Ore](https://user-images.githubusercontent.com/20498895/144442192-972a2853-0ae2-4081-bd59-b31d0935a03f.png)

![Gold Ore](https://user-images.githubusercontent.com/20498895/144442221-cbcca6d2-8a0d-43a2-8632-12099ba993e2.png)

![Diamond Ore](https://user-images.githubusercontent.com/20498895/144442211-2e36fcbc-48a4-4c22-85b5-4fd1e98784d9.png)
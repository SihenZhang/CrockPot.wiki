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
event.recipes.crockpot.foodValues(foodvalues, istag, ...id)
event.recipes.crockpot.foodValues(foodvalues, istag, ...id).define(string)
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

# Explosion Crafting Recipe
```javascript
event.recipes.crockpot.explosionCrafting(output, input)
event.recipes.crockpot.explosionCrafting(output, input, lossrate)
event.recipes.crockpot.explosionCrafting(output, input, lossrate, onlyblock)
event.recipes.crockpot.explosionCrafting(output, input).lossRate(int).onlyBlock()
event.recipes.crockpot.explosionCrafting(output, input).lossRate(int).onlyBlock(boolean)
```

Here are some examples.

```javascript
event.recipes.crockpot.explosionCrafting("9x minecraft:diamond", "#forge:storage_blocks/diamond")
event.recipes.crockpot.explosionCrafting("minecraft:diamond", "minecraft:dirt").lossRate(0.9).onlyBlock()
```

![Diamond Block to Diamond](https://user-images.githubusercontent.com/20498895/144563701-3d0c5995-84a6-4cdc-b912-a81847f2bee3.png)

![Dirt to Diamond](https://user-images.githubusercontent.com/20498895/144563689-7b0279ac-ed0e-47e8-8696-c846fe6c489a.png)

# Piglin Bartering Recipe

```javascript
event.recipes.crockpot.piglinBartering(input)
event.recipes.crockpot.piglinBartering(output, input)
event.recipes.crockpot.piglinBartering([outputs], input)
event.recipes.crockpot.piglinBartering(output, input)
    .weightedOutput(object)
    .weightedOutput(item)
    .weightedOutput(item, weight)
    .weightedOutput(item, count, weight)
    .weightedOutput(item, min, max, weight)
```

Here are some examples.

**Note: Outputs of Piglin Bartering Recipe doesn't support KubeJS's syntax for describing `ItemStack` with count (eg. `"9x minecraft:diamond"`).**

```javascript
event.recipes.crockpot.piglinBartering([
    { item: "minecraft:iron_ingot", count: { min: 1, max: 2}, weight: 3 },
    { item: "minecraft:gold_ingot", weight: 2 },
    "minecraft:diamond"], "#forge:stone")
    .weightedOutput("minecraft:coal", 1, 4, 4)
    .weightedOutput("minecraft:cobblestone", 2, 4)
    .weightedOutput({ item: "minecraft:lapis_lazuli", count: 2 })
event.recipes.crockpot.piglinBartering("minecraft:sand").weightedOutput("minecraft:glass")
```

![Stone](https://user-images.githubusercontent.com/20498895/145020962-9b974c7e-6bb0-45df-a6cf-c05cf4f17dd4.png)

![Sand](https://user-images.githubusercontent.com/20498895/145020967-3538624e-fa5a-4075-99a6-26c63c4f02fe.png)
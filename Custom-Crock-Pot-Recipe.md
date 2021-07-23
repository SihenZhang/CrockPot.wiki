# Custom Crock Pot Recipe

Crock Pot use **datapack** to define Crock Pot Recipe. So, if you want to custom Crock Pot Recipe, you need to create a datapack first.

## Add Crock Pot Recipe

First, you need to create folder `crock_pot` in your datapack. And then you can create JSON files to define Crock Pot Recipes. The syntax format is as follows.

>* **`result`**: A JSON object used to describe the result item of the recipe.
>
>  * **`id`**: The namespace id of the item.
>
>  * **`Count`**: The count of the item.
>
>* **`requirements`**: A JSON array used to describe the requirements of the recipe. It contains JSON objects used to describe the specific requirement.
>
>* **`cookTime`**: An integer value used to describe the cooking time (tick) of the recipe.
>
>* **`priority`**: An integer value used to describe the priority of the recipe. If the input matches two different recipes, the recipe with the higher priority will eventually be matched.
>
>* **`weight`**: An integer value used to describe the weight of the recipe. The value should be greater than 0. If the input matches two different recipes with the same priority, it will match a random one based on the weight. The higher the weight of the recipe, the higher the probability that the recipe will be randomly matched.
>
>* **`potLevel`**: An integer value used to describe the level of Crock Pot required for the recipe. `0` is the Basic Crock Pot, `1` is the Advanced Crock Pot and `2` is the Ultimate Crock Pot.

There are 8 types of requirements for the recipe.

* **`category_max`**: The maximum value of the corresponding food category of the input. (`input <= max `)
* **`category_max_exclusive`**:  The maximum value of the corresponding food category of the input (not including this value itself). (`input < max `)
* **`category_min`**: The minimum value of the corresponding food category of the input. (`input >= min `)
* **`category_min_exclusive`**:  The minimum value of the corresponding food category of the input (not including this value itself). (`input > min `)

The types above have a similar syntax format.

> * **`type`**: A string value used to describe the type of the requirement.
> * **`category`**: A string value used to describe the food category. It should be `MEAT`, `MONSTER`, `FISH`, `EGG`, `FRUIT`, `VEGGIE`, `DAIRY`, `SWEETENER`, `FROZEN` and `INEDIBLE`.
> * **`max`**: A float value used to describe the maximum value of the corresponding food category of the input. **It's required if the type is `category_max` or `category_max_exclusive`.**
> * **`min`**: A float value used to describe the minimum value of the corresponding food category of the input. **It's required if the type is `category_min` or `category_min_exclusive`.**

* **`must_contain_ingredient`**: The input contains at least a certain number of specific ingredients.
* **`must_contain_ingredient_less_than`**: The input contains at most a certain number of specific ingredients.

The types above have a similar syntax format.

> * **`type`**: A string value used to describe the type of the requirement.
> * **`ingredient`**: A JSON object or JSON array used to describe the ingredient. The syntax format of ingredient can be found in [Recipe/Ingredient – Official Minecraft Wiki (fandom.com)](https://minecraft.fandom.com/wiki/Recipe/Ingredient).
> * **`quantity`**: An integer value used to describe the count of the ingredient.

* **`combination_and`**: A combination requirement that requires both requirements to be met.
* **`combination_or`**: A combination requirement that requires any one of the requirements to be met.

The types above have a similar syntax format.

> * **`type`**: A string value used to describe the type of the requirement.
> * **`first`**: A JSON object used to describe the first requirement.
> * **`second`**: A JSON object used to describe the second requirement.

Here is an example in Crock Pot mod. This recipe requires **1 `asparagus`** or **1 `tomato`**, and `veggie` values should be **greater than 2.0**, `frozen` values should be greater than **0.0**, **no `meat`**, **no `inedible`** and **no `egg`**.

```json
{
  "result": {
    "id": "crockpot:veg_stinger",
    "Count": 1
  },
  "requirements": [
    {
      "type": "combination_or",
      "first": {
        "type": "must_contain_ingredient",
        "ingredient": {
          "tag": "forge:vegetables/asparagus"
        },
        "quantity": 1
      },
      "second": {
        "type": "must_contain_ingredient",
        "ingredient": {
          "tag": "forge:vegetables/tomato"
        },
        "quantity": 1
      }
    },
    {
      "type": "category_min_exclusive",
      "category": "VEGGIE",
      "min": 2.0
    },
    {
      "type": "category_min_exclusive",
      "category": "FROZEN",
      "min": 0.0
    },
    {
      "type": "category_max",
      "category": "MEAT",
      "max": 0.0
    },
    {
      "type": "category_max",
      "category": "INEDIBLE",
      "max": 0.0
    },
    {
      "type": "category_max",
      "category": "EGG",
      "max": 0.0
    }
  ],
  "cookTime": 200,
  "weight": 1,
  "priority": 15,
  "potLevel": 1
}
```


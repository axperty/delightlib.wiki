
## Quick Links

* [1. Setting Up Your Tools](#1-setting-up-your-tools)
* [2. Preparing the Workspace](#2-preparing-the-workspace)
* [3. Configuring Dependencies](#3-configuring-dependencies)
* [4. Writing the Main Class](#4-writing-the-main-class)
* [5. Creating Knives](#5-creating-knives)
* [6. Creating Food](#6-creating-food)
* [7. Creating Cabinets](#7-creating-cabinets)
* [8. Creating Placeable Food Items](#8-creating-placeable-food-items)
* [9. Creating Crops](#9-creating-crops)
* [10. Adding Recipes](#10-adding-recipes)
* [11. Creating Crates and Bags](#11-creating-crates-and-bags)
* [12. Generating Files](#12-generating-files)
* [13. Adding Custom Textures](#13-adding-custom-textures)
* [14. Adding Custom Translations](#14-adding-custom-translations)

***

## Create your own Farmer's Delight add-on

If you're a beginner, it's recommended to follow this guide step by step.
After creating any custom items, blocks, or crops, don't forget to generate files as shown in the [12. Generating Files](#12-generating-files) section, otherwise they won't be displayed correctly in-game.

**1. Setting Up Your Tools**

You need specific programs to write and build Minecraft mods. You need to download an IDE [Integrated Development Environment](https://en.wikipedia.org/wiki/Integrated_development_environment) to customize your Minecraft mod. The recommended program is [IntelliJ IDEA](https://www.jetbrains.com/idea/) by JetBrains. It is free and includes an optional Ultimate subscription plan with extra features:

* [Download and install IntelliJ IDEA](https://www.jetbrains.com/idea/download/) from their official website for your operating system.
* If you need help installing, click on the `Installation instructions` link on the right side of the website.

**2. Preparing the Workspace**

Creating a Minecraft mod requires a mod template to start. We will use the NeoForge loader template for this guide.

1. Go to the [NeoForge Mod Generator](https://neoforged.net/mod-generator/) website.
2. On this page, customize your `Mod Name` and `Package Name`.
3. Your `Mod ID` will be set automatically, remember it.
4. Change the `Minecraft Version` dropdown to `1.21.1`.
5. Click the blue `Download Mod Project` button.
6. Extract the downloaded `.zip` file into a new empty folder on your computer.
7. Open IntelliJ IDEA.
8. Click `Open` and select the folder where you extracted the mod template files.
9. The program will start downloading the required Minecraft files. This takes a few minutes. A progress bar will appear at the bottom of the screen.

**3. Configuring Dependencies**

Your mod needs to be linked to Farmer's Delight and Delight Lib to work and use their features.

1. Open the file named `build.gradle` in your project folder. 
2. Find the `dependencies` block and add these two lines. Replace the X and Y placeholders with the version numbers you want to use:
```groovy
dependencies {
    implementation "curse.maven:farmers-delight-398521:8007613"
    implementation "curse.maven:delight-api-XXXXXXX:YYYYYYY"
}
````
3. Open the file named `neoforge.mods.toml` located inside the `src/main/resources/META-INF` folder. Add these blocks to tell the game your mod requires these other mods to run. Replace `yourmodid` with your own mod ID:
```toml
[[dependencies.yourmodid]]
    modId="delightapi"
    type="required"
    versionRange="*"

[[dependencies.yourmodid]]
    modId="farmersdelight"
    type="required"
    versionRange="*"
```

**4. Writing the Main Class**

1. Go to the `src/main/java` folder in IntelliJ IDEA.
2. Open the main class file. It should have your mod's name on it. For this example we will use `MyMod` for the name.
3. Write the following code and replace the `mymod` and `MyMod` values for your mod's name. You will have to replace your existing code in your main class:
```java
@Mod("mymod")
public class MyMod {
    public MyMod(IEventBus bus, ModContainer container) {
        var addon = DelightAddon.create("mymod", bus)
            .withCreativeTab("My Mod", () -> new ItemStack(Items.BREAD));
            
        // The rest of your code will go here when you add custom items or blocks.
    }
}
```

Do not use spaces when replacing `DelightAddon.create("mymod", bus)` for your mod's name!

The `@Mod` tag tells the game this is a mod. The `DelightAddon.create` line sets up the tools we need to make items easily. It creates a custom tab in the creative inventory with a bread icon. You can customize the icon to any item you like. You must create an item first.

Now that you set up your main class, you are ready to add custom items or blocks. In the next steps choose any item you want to add. You do not have to add all of them. These are examples.

**5. Creating Knives**

To add a basic copper knife:
```java
addon.knife("copper_knife", Tiers.STONE).build();
```

To add an advanced knife with custom stats:
```java
addon.knife("netherite_knife", Tiers.NETHERITE)
    .attackDamage(1.0f)
    .attackSpeed(-1.8f)
    .fireResistant()
    .build();
```

Using `.fireResistant()` makes the item immune to fire or lava. This creates a custom knife with your own attack damage and attack speed values.

**6. Creating Food**

To add a simple food item like a fried egg:
```java
addon.food("fried_egg").nutrition(4).saturation(0.4f).fast().build();
```

This creates a fried egg with a 4 nutrition value and 0.4 saturation value. It can be consumed fast. These values can be customized or removed.

To add a soup that returns an empty bowl when eaten:
```java
addon.food("beef_stew")
    .nutrition(12).saturation(0.8f)
    .bowlFood()
    .withNourishment(FoodDuration.MEDIUM)
    .build();
```

This creates a beef stew with a 12 nutrition value and 0.8 saturation value. The `.bowlFood()` property tells the game to return a bowl item after consumption. The `.withNourishment(FoodDuration.MEDIUM)` gives the nourishment effect from Farmer's Delight with a medium duration. You can use `BRIEF`, `SHORT`, and `LONG`. These values can be customized or removed.

**7. Creating Cabinets**

Cabinet blocks require more information. Storage blocks need a crafting recipe defined in the code.

To add a custom spruce cabinet:
```java
addon.cabinet("spruce_cabinet")
    .recipe(b -> b.grid("SSS", "T T", "SSS")
                  .define('S', "minecraft:spruce_slab")
                  .define('T', "minecraft:spruce_trapdoor"))
    .build();
```

The code `b.grid("SSS", "T T", "SSS")` tells the game the position of the needed items in the crafting table. The rows are in order. The code `.define('S', "minecraft:spruce_slab")` and `.define('T', "minecraft:spruce_trapdoor")` defines what items must be used to craft it. This creates a custom cabinet made from wooden blocks.

**8. Creating Placeable Food Items**

To add a placeable pie:
```java
addon.food("cherry_pie_slice").nutrition(3).saturation(0.3f).fast().build();
addon.placeableFood("cherry_pie").asPie("cherry_pie_slice").build();
```

First register the slice item you get when cutting the pie with a knife. Then create the pie itself. Reference `"cherry_pie_slice"` in `.asPie("cherry_pie_slice")` to let the game know what slice item to give. This creates a cherry pie you can place and cut with your knife.

**9. Creating Crops**

To add a crop like corn:
```java
addon.crop("corn").build();
```

To add an edible crop:
```java
addon.crop("tomato").asFood(2, 0.3f).build();
```

To add a crop where the item is the seed like onions:
```java
addon.crop("onion").asFood(1, 0.1f).seedIsItem().build();
```

Using `.asFood(x, x)` tells the game the crop is consumable. It sets its nutrition and saturation values. This creates an item, seeds, and the crop you see when you grow it with one line of code.

**10. Adding Recipes**

You can add recipes for the cooking pot or the regular crafting table.

To add a cooking pot recipe for the beef stew:
```java
addon.cookingRecipe("beef_stew")
    .addIngredient("minecraft:cooked_beef")
    .addIngredient("minecraft:carrot")
    .addIngredient("minecraft:potato")
    .result("mymod:beef_stew")
    .experience(1.0f)
    .cookingTime(200)
    .recipeBookTab("meals")
    .build();
```

The cooking pot can hold up to 6 item slots of different ingredients. This creates a beef stew using cooked beef, carrot, and potato. It gives experience and has a cooking time of 200 ticks. Using `.recipeBookTab("meals")` adds the recipe to the recipe book on the cooking pot screen.

To add a crafting table shaped recipe:
```java
addon.shapedRecipe("example_block")
	.grid("SSS", "SWS", "SSS")
	.define('S', "minecraft:stone")
	.define('W', "minecraft:water_bucket")
	.result("mymod:example_block")
	.build();
```

The code `grid("SSS", "SWS", "SSS")` tells the game the position of the needed items in the crafting table. The rows are in order. The code `.define('S', "minecraft:stone")` and `.define('W', "minecraft:water_bucket")` defines what materials must be used.

To add a crafting table shapeless recipe:
```java
addon.shapelessRecipe("example_item")
    .addIngredient("minecraft:apple")
    .addTagIngredient("forge:seeds")
    .result("mymod:apple_with_seeds", 2)
    .build();
```

A shapeless recipe does not require items to be placed in a specific order in the crafting table. The `.addIngredient("minecraft:apple")` and `.addTagIngredient("forge:seeds")` lines define the required items. The `.result("mymod:apple_with_seeds", 2)` line defines the output item and the amount you get.

**11. Creating Crates and Bags**

To create a crate block:
```java
addon.crate("tomato_crate")
    .recipe(b -> b.grid("###", "###", "###").define('#', "mymod:tomato"))
    .build();
```

To create a bag block:
```java
addon.bag("rice_bag")
    .recipe(b -> b.grid("###", "###", "###").define('#', "mymod:rice"))
    .build();
```

The code `b.grid("###", "###", "###")` tells the game the position of the items in the crafting table. The code `.define('#', "mymod:block_name")` defines the item used to craft it. This creates a crate or bag. Crates can be broken with an axe. Bags can be broken by hand.

**12. Generating Files**

Minecraft needs files to understand blocks and items. Delight Lib creates most of them automatically. You must do this every time you add a new item or block.

1. Open the Terminal tab at the bottom of IntelliJ IDEA. Type this command and press enter: `gradlew runData`.
2. If that fails, try `./gradlew runData`.
3. The code will generate your item models, translations, loot tables, and tags inside the `src/generated/resources` folder. This takes a few minutes. Do not add custom texture files here. They will be deleted every time you run `gradlew runData`.

You will see a `BUILD SUCCESSFUL in Xs` message in the console. This means all files were created.

**13. Adding Custom Textures**

1. You need to draw the images for your items or blocks. Create the following folder structure in `src/main/resources/` and place your PNG image files there. Replace `mymod` with your mod name:
```plaintext
assets/mymod/textures/item/
    emerald_knife.png
    garlic_bread.png

assets/mymod/textures/block/
    oak_cabinet_front.png
    oak_cabinet_front_open.png
    oak_cabinet_side.png
    oak_cabinet_top.png
```
2. Launch the game using the play button in IntelliJ IDEA or inside the terminal by typing `gradle runClient` or `./gradle runClient`.
3. Once you create a world, your custom items will appear in the creative inventory tab.

**14. Adding Custom Translations**

English translations are added automatically when you generate files for your items and blocks. You cannot have two `en_us.json` files in your add-on. The game will not launch.

1. Inside `src/main/resources`, create a folder named `assets`. You might have this folder if you added custom textures. You do not need to create it again.
2. Create a `.json` file with the language you want to translate. Check the list of in-game locale codes on the [Minecraft wiki](https://minecraft.wiki/w/Language#Languages).
3. The complete folder path must look like this: `src/main/resources/assets/mymod/lang/xx_xx.json`.
4. Open the language file you created.
5. If you registered an item as `garlic_bread` and a block as `garlic_crate`, you must translate them like this:
```json
{
	"item.mymod.garlic_bread": "Pan de ajo",
	"block.mymod.garlic_crate": "Cajón de ajo"
}
```
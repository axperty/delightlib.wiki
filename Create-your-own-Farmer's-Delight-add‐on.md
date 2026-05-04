## Quick Links

- [1. Setting Up Your Tools](#1-setting-up-your-tools)
- [2. Use Delight Lib Templates (Recommended)](#2-use-delight-lib-templates-(recommended))
- [3. Preparing the Workspace](#3-preparing-the-workspace)
- [4. Configuring Dependencies](#4-configuring-dependencies)
- [5. Writing the Main Class](#5-writing-the-main-class)
- [6. Creating Knives](#6-creating-knives)
- [7. Creating Food](#7-creating-food)
- [8. Creating Cabinets](#8-creating-cabinets)
- [9. Creating Placeable Food Items](#9-creating-placeable-food-items)
- [10. Creating Crops](#10-creating-crops)
- [11. Adding Recipes](#11-adding-recipes)
- [12. Creating Crates and Bags](#12-creating-crates-and-bags)
- [13. Generating Files](#13-generating-files)
- [14. Adding Custom Textures](#14-adding-custom-textures)
- [15. Adding Custom Translations](#15-adding-custom-translations)
- [16. Building Your Add-on](#16-building-your-add-on)
- [17. Things to Consider](#17-things-to-consider)

## Create your own Farmer's Delight add-on

If you're a beginner, it's recommended to follow this guide step by step.
After creating any custom items, blocks, or crops, don't forget to generate files as shown in the [13. Generating Files](#13-generating-files) section, otherwise they won't be displayed correctly in-game.

## 1. Setting Up Your Tools

You need specific programs to write and build Minecraft mods. You need to download an IDE [Integrated Development Environment](https://en.wikipedia.org/wiki/Integrated_development_environment) to customize your Minecraft mod. The recommended program is [IntelliJ IDEA](https://www.jetbrains.com/idea/) by JetBrains. It is free and includes an optional Ultimate subscription plan with extra features:

* [Download and install IntelliJ IDEA](https://www.jetbrains.com/idea/download/) from their official website for your operating system.
* If you need help installing, click on the `Installation instructions` link on the right side of the website.

## 2. Use Delight Lib Templates (Recommended)

You can use Delight Lib templates which contain everything you need to start making your Farmer's Delight add-on in a few minutes instead of creating it manually, these templates include pre-registered items and blocks which you can customize later:

1. [Download Delight Lib Templates](https://github.com/axperty/delightlib-templates) from the GitHub repository.
2. Select a version and loader on the select box, they must look something like `X.X.X/X.X-loader`.
3. Click on the green `Code` button.
4. Click on `Download ZIP`, this will download the whole template for the version and loader you selected before.
5. Extract the downloaded `.zip` file into a new empty folder on your computer.
6. Open IntelliJ IDEA.
7. Click `Open` and select the folder where you extracted the mod template files.
8. The program will start downloading the required Minecraft files. This takes a few minutes. A progress bar will appear at the bottom of the screen.
9. Remember to follow step [13. Generating Files](#13-generating-files) every time you add or modify a custom item or block.
10. Skip to step [6. Creating Knives](#6-creating-knives) to continue creating your add-on.

## 3. Use Loader Templates

Creating a Minecraft mod requires a mod template to start. Choose your preferred loader below:

### NeoForge Loader

1. Go to the [NeoForge Mod Generator](https://neoforged.net/mod-generator/) website.
2. On this page, customize your `Mod Name` and `Package Name`.
3. Your `Mod ID` will be set automatically, remember it.
4. Change the `Minecraft Version` dropdown to `1.21.1`.
5. Click the blue `Download Mod Project` button.
6. Extract the downloaded `.zip` file into a new empty folder on your computer.
7. Open IntelliJ IDEA.
8. Click `Open` and select the folder where you extracted the mod template files.
9. The program will start downloading the required Minecraft files. This takes a few minutes. A progress bar will appear at the bottom of the screen.

### Forge Loader

1. Go to the [Forge Files](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html) website.
2. On the `Download Recommended` section, click on the `Mdk` button.
3. Extract the downloaded `.zip` file into a new empty folder on your computer.
4. Open IntelliJ IDEA.
5. Click `Open` and select the folder where you extracted the mod template files.
6. The program will start downloading the required Minecraft files. This takes a few minutes. A progress bar will appear at the bottom of the screen.
7. Open IntelliJ IDEA.
8. Click `Open` and select the folder where you extracted the mod template files.
9. The program will start downloading the required Minecraft files. This takes a few minutes. A progress bar will appear at the bottom of the screen.

### Fabric Loader

1. Go to the [Fabric Template Mod Generator](https://fabricmc.net/develop/template/) website.
2. On this page, customize your `Mod Name` and `Package Name`.
3. Your `mod ID` will be set automatically or you can use a custom one, remember it.
4. Change the `Minecraft Version` dropdown to `1.20.1`.
5. In the `Advanced Options` section, make sure to select `Mojang Mappings`.
6. Click on the blue `Download Template (.ZIP)` button.


## 4. Configuring Dependencies

Your mod needs to be linked to Farmer's Delight and Delight Lib to work and use their features.

1. Open the file named `build.gradle` in your project folder. 
2. Open the CurseForge web pages for your specific Farmer's Delight loader and Delight Lib. You will need to copy code from both sites:
    1. [Farmer's Delight (Forge/NeoForge)](https://www.curseforge.com/minecraft/mc-mods/farmers-delight/files/all?page=1&pageSize=20&showAlphaFiles=hide) or [Farmer's Delight Refabricated (Fabric)](https://www.curseforge.com/minecraft/mc-mods/farmers-delight-refabricated/files/all?page=1&pageSize=20&showAlphaFiles=hide).
	2. [Delight Lib (All loaders)](https://www.curseforge.com/minecraft/mc-mods/delight-lib/files/all?page=1&pageSize=20&showAlphaFiles=hide).
3. Click the `Filter by` and choose your Minecraft version and loader, this will be the version and loader you will use for your add-on.
4. Click the top file in the list to view the most recent release.
5. Expand the `Curse Maven Snippet` section and use the copy button to save the `implementation` or `modImplementation` text, repeat this for both mods.
6. Find the `dependencies` block inside your `build.gradle` file.
7. Paste both copied text lines into that section:
```groovy
dependencies {
    implementation "curse.maven:farmers-delight-XXXXXXX:YYYYYYY"
    implementation "curse.maven:delight-lib-XXXXXXX:YYYYYYY"
}
````

8. Find the `repositories` block inside your `build.gradle` file.
9. Add `cursemaven` as a repository like this:
```groovy
repositories {  
    maven {  
        url "https://cursemaven.com"  
    }  
}
```

10. Open your metadata file, this file is located in your project's folder and it has a different name depending what loader you're using:

- Forge: `mods.toml` (located in `src/main/resources/META-INF`)
- NeoForge: `neoforge.mods.toml` (located in `src/main/templates/META-INF`)
- Fabric: `fabric.mod.json` (located in `src/main/resources`)

9. Add these code lines for your loader:

- Forge/NeoForge:
```toml
[[dependencies.${mod_id}]]
modId="farmersdelight"
type="required"
versionRange="*"
ordering="NONE"
side="BOTH"

[[dependencies.${mod_id}]]
modId="delightlib"
type="required"
versionRange="*"
ordering="NONE"
side="BOTH"
```

- Fabric:
```json
"depends": {
    // ...rest of the dependencies go here.
    "farmersdelight": "*",
    "delightlib": "*"
  }
```
## 5. Writing the Main Class

1. Go to the `src/main/java` folder in IntelliJ IDEA.
2. Open the main class file. It should have your mod's name on it or a generic name.
3. Write the following code and replace the `mymod` and `MyMod` values for your mod's name. You will have to replace your existing code in your main class:

- Forge:
```java
package com.example.examplemod; // Replace this line with your mod's name.

import com.axperty.delightlib.api.DelightAddon;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;

@Mod("mymod")
public class MyMod {
    public MyMod(IEventBus bus, ModContainer container) {
        var addon = DelightAddon.create("mymod", bus)
            .withCreativeTab("My Mod", () -> new ItemStack(Items.BREAD));
            
        // The rest of your code will go here when you add custom items or blocks.
    }
}
```

- NeoForge:
```java
package com.example.examplemod; // Replace this line with your mod's name.

import com.axperty.delightlib.api.DelightAddon;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

import net.neoforged.bus.api.IEventBus;
import net.neoforged.fml.ModContainer;
import net.neoforged.fml.common.Mod;
import net.neoforged.fml.event.lifecycle.FMLCommonSetupEvent;

@Mod("mymod")
public class MyMod {
    public MyMod(IEventBus bus, ModContainer container) {
        var addon = DelightAddon.create("mymod", bus)
            .withCreativeTab("My Mod", () -> new ItemStack(Items.BREAD));
            
        // The rest of your code will go here when you add custom items or blocks.
    }
    private void commonSetup(final FMLCommonSetupEvent event) {}
}
```

- Fabric:
```java
package com.example.examplemod; // Replace this line with your mod's name.

import com.axperty.delightlib.api.DelightAddon;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

import net.fabricmc.api.ModInitializer;

public class MyMod implements ModInitializer {
    public static final String MOD_ID = "mymod";
    public static DelightAddon addon;

    @Override
    public void onInitialize() {
        addon = DelightAddon.create(MOD_ID)
                .withCreativeTab("My Mod", () -> new ItemStack(Items.BREAD));
                
        // The rest of your code will go here when you add custom items or blocks.
        addon.build();
    }
}
```

4. You might have to add `imports` to the top of your class as you start adding items or blocks.
5. Do not use spaces when replacing `DelightAddon.create("mymod", bus)` for your mod's name! All names must be in lowercase.
6. Now that you set up your main class, you are ready to add custom items or blocks. In the next steps choose any item you want to add. You do not have to add all of them. These are examples.

## 6. Creating Knives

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

## 7. Creating Food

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

## 8. Creating Cabinets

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

## 9. Creating Placeable Food Items

To add a placeable pie:
```java
addon.food("cherry_pie_slice").nutrition(3).saturation(0.3f).fast().build();
addon.placeableFood("cherry_pie").asPie("cherry_pie_slice").build();
```

First register the slice item you get when cutting the pie with a knife. Then create the pie itself. Reference `"cherry_pie_slice"` in `.asPie("cherry_pie_slice")` to let the game know what slice item to give. This creates a cherry pie you can place and cut with your knife.

## 10. Creating Crops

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

## 11. Adding Recipes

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

## 12. Creating Crates and Bags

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

## 13. Generating Files

Minecraft needs files to understand blocks and items. Delight Lib creates most of them automatically. You must do this every time you add a new item or block.

1. Open the Terminal tab at the bottom of IntelliJ IDEA. Type this command depending what loader you're using:
   
- Forge: `gradle runData`
- NeoForge: `gradle runData`
- Fabric: `gradle runDatagen`

2. The code will generate your item models, translations, loot tables, and tags inside the `src/generated/resources` folder. This takes a few minutes. Do not add custom texture files here. They will be deleted automatically every time you generate data.
3. You will see a `BUILD SUCCESSFUL in Xs` message in the console. This means all files were created without any issues.
4. If you see a `BUILD FAILED` message in the console, you will be able to see what caused the issue. But sometimes these issues are hard solve if you're a beginner, if you couldn't fix the exact issue, don't worry, ask me for help on my [Discord server](https://discord.gg/z2E7Q78v8X), I'll be happy to assist.

## 14. Adding Custom Textures

1. Create the following folder structure inside `src/main/resources/` so you can place your texture image files there:
   
<img width="200" alt="texture_folder_structure" src="https://github.com/user-attachments/assets/a650745e-c91a-4acf-bc8a-53ac62cd31ac" />

2. When you create a custom crate, bag, or cabinet, Delight Lib will look for textures that contain these prefixes inside your `textures/block` folder, this applies to each one of the blocks that you add:

- Crates:
  - `textures/block/[custom_name]_crate_side.png`
  - `textures/block/[custom_name]_crate_top.png`
  - `textures/block/[custom_name]_crate_bottom.png`

- Bags:
  - `textures/block/[custom_name]_bag_side.png`
  - `textures/block/[custom_name]_bag_top.png`
  - `textures/block/[custom_name]_bag_bottom.png`

- Cabinets:
  - `textures/block/[custom_name]_cabinet_front.png`
  - `textures/block/[custom_name]_cabinet_front_open.png`
  - `textures/block/[custom_name]_cabinet_side.png`
  - `textures/block/[custom_name]_cabinet_top.png`

- Crops:
  - `textures/block/[custom_name]crop_stage0.png`
  - `textures/block/[custom_name]crop_stage1.png`
  - `textures/block/[custom_name]crop_stage2.png`
  - `textures/block/[custom_name]crop_stage3.png`
  - `textures/block/[custom_name]crop_stage4.png`
  - `textures/block/[custom_name]crop_stage5.png`
  - `textures/block/[custom_name]crop_stage6.png`
  - `textures/block/[custom_name]crop_stage7.png`

- Placeable Foods:
  -  These are technically blocks, because placeable foods can have different textures and shapes, this means you need to create them using [Blockbench](https://web.blockbench.net/). [Watch these series of tutorials](https://www.youtube.com/watch?v=dsax5p4brN8&list=PLvULVkjBtg2SezfUA8kHcPUGpxIS26uJR) if you want to learn how to use it. If you don't want to add placeable food items now, you can skip this explanation and add standard food items instead.
  - Once you have your own food model, place the all the texture files you used inside this folder:

   - `textures/block/[custom_name]_side.png`
   - `textures/block/[custom_name]_top.png`

  - Now you have to export your model files in [Blockbench](https://web.blockbench.net/) by going to `File` > `Export` > `Export Block/Item Model` and save the `.json` file inside this folder structure:

<img width="200" alt="models_folder_structure" src="https://github.com/user-attachments/assets/ce630d85-69cc-4f2e-a563-421e7a8431d8" />

  - You also need a item texture for your placeable food model, so it shows correctly in your inventory, once you created the texture, save it inside `textures/item`.
  
3. When you create items like a knife or a standard food item, Delight Lib will look for textures files that have the same name of your custom item:

- Items:
  - `textures/item/[custom_name].png`

3. If you want to see if everything works, launch the game using the play button in IntelliJ IDEA or inside the terminal by typing `gradle runClient`.
4. Once you create a world, your custom items or blocks will appear in the creative inventory tab. If for some reason, your items have a black and purple texture, this means Minecraft wasn't able to find the texture, check if the image files are in their correct location or if their file name doesn't have a typo.

## 15. Adding Custom Translations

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

## 16. Building Your Add-on

If you want to publish your add-on on major Minecraft modding platforms such as CurseForge and Modrinth, you will need a `.jar` file that lets other users download your add-on.

1. Make sure to copy and paste the  [Farmer's Delight](https://github.com/vectorwing/FarmersDelight/blob/1.21/LICENSE) and [Delight Lib](https://github.com/axperty/delightlib/blob/1.3.1/1.21-neoforge/LICENSE) licenses before publishing as it's required for legal use of this software. [See the license here](https://github.com/axperty/delightlib/blob/1.3.1/1.21-neoforge/LICENSE).
2. Open the Terminal tab at the bottom of IntelliJ IDEA.
3. Type this command: `gradle build`
4.  You will see a `BUILD SUCCESSFUL in Xs` message in the console. This means your add-on file was created without any issues.
5. If you see a `BUILD FAILED` message in the console, you will be able to see what caused the issue. But sometimes these issues are hard solve if you're a beginner, if you couldn't fix the exact issue, don't worry, ask me for help on my [Discord server](https://discord.gg/z2E7Q78v8X), I'll be happy to assist.
6. You can find the compiled `.jar` file in `build/libs`.
7. The file you see there is ready to publish.
8. Make sure your add-on works correctly before uploading it. You can test your mod locally by typing this command in the Terminal tab: `gradle runClient` or by creating an instance in your preferred Minecraft launcher, it's highly recommended to use the CurseForge App or Modrinth App for this:
- [Download and install CurseForge App](https://www.curseforge.com/download/app) from their official website.
- [Download and install Modrinth App](https://modrinth.com/app) from their official website.
9. When uploading your mod's file to a Minecraft modding platform, make sure to add Farmer's Delight/Farmer's Delight Refabricated and Delight Lib as a required dependency.

Modrinth App might have issues if you're using a Linux-based distribution, if it's unstable, please try [Prism Launcher](https://prismlauncher.org/download).

## 17. Things to Consider

1. Make sure that your add-on **contains the [Farmer's Delight](https://github.com/vectorwing/FarmersDelight/blob/1.21/LICENSE) and [Delight Lib](https://github.com/axperty/delightlib/blob/1.3.1/1.21-neoforge/LICENSE) licenses in your project before publishing to avoid copyright issues or project removal**. Licenses are already included in [Delight Lib Templates](https://github.com/axperty/delightlib-template/blob/2.4.1/1.20-fabric/LICENSE).
2. **It's not guaranteed that you will get approval when uploading your project**. Platforms like [CurseForge](https://www.curseforge.com/) and [Modrinth](https://www.modrinth.com) carefully review every new submission. They will check your project to ensure it follows their specific rules before making it available for players to download. Check the [mod authors terms in CurseForge](https://legal.overwolf.com/docs/curseforge/mod-authors-terms/) and [content rules on Modrinth](https://modrinth.com/legal/rules) before publishing.
3. **Delight Lib is not associated in any way with Farmer's Delight, Mojang, or Microsoft**. The developer of Delight Lib provides this software strictly as a tool. They do not monitor or control your actions. **You are the only person accountable for any consequences that result from running the program. If your use of the code causes problems or violates platform rules, you bear the sole blame. The creator built this project with good intentions.** The clear expectation is that you will apply the software ethically and legally. Using the tool to cause harm or disrupt other services directly violates the core purpose of the project. For more information, please check the [Delight Lib license](https://github.com/axperty/delightlib/blob/1.3.1/1.21-neoforge/LICENSE).
4. If you need help or have questions about Delight Lib, contact me on my [Discord server](https://discord.gg/z2E7Q78v8X).
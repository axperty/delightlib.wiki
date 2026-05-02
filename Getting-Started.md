This guide details how to implement Delight Lib to streamline the creation of Farmer's Delight add-ons. It covers the fluent API for registering content and the internal architecture of the library.

## How Delight Lib Works

Delight Lib is designed to remove the "boilerplate" overhead of Minecraft modding by automating the most repetitive tasks: registration and resource generation.

### Centralized Registry Management

Instead of manually creating and managing multiple `DeferredRegister` objects for items, blocks, and block entities, the `DelightAddon` class acts as a single point of control. When you initialize it, it handles the setup of all necessary Forge/NeoForge registers and attaches them to your mod's event bus automatically.

### The Builder & Memory Map Pattern

When you use a builder like `.food()` or `.cabinet()`, calling `.build()` does two things:
1.  It registers the object (and its associated blocks/items) into the game registry.
2.  It saves the object's properties into an internal **Memory Map**.

### Automated Data Pipeline

The library listens for the `GatherDataEvent` automatically. During this phase, it reads the metadata stored in the Memory Map and uses custom DataProviders to generate:
- **Blockstate & Model JSONs**: Standard orientations for cabinets, crates, and crops.
- **Loot Tables**: Explosion-resistant drops and complex crop harvesting logic.
- **Recipes**: Crafting table and Cooking Pot JSONs.
- **Lang Files**: Automatic title-casing of registry names for `en_us.json`.

## Quick Links

- [1. Dependencies](#1-dependencies)
- [2. Main Class Entrypoint](#2-main-class-entrypoint)
- [3. Creating Knives](#3-creating-knives)
- [4. Creating Food](#4-creating-food)
- [5. Creating Cabinets](#5-creating-cabinets)
- [6. Creating Placeable Food Items](#6-creating-placeable-food-items)
- [7. Creating Crops](#7-creating-crops)
- [8. Adding Recipes](#8-adding-recipes)
- [9. Creating Crates and Bags](#9-creating-crates-and-bags)
- [10. Generating Files](#10-generating-files)

## 1. Dependencies

Add the following to your `build.gradle` to link Farmer's Delight and Delight Lib:

```groovy
dependencies {
    implementation "curse.maven:farmers-delight-398521:8007613"
    implementation "curse.maven:delight-api-XXXXXXX:YYYYYYY"
}
```

In your `neoforge.mods.toml` or `mods.toml` file, declare the required dependencies:

```toml
[[dependencies.yourmodid]]
modId="delightlib"
type="required"
versionRange="*"

[[dependencies.yourmodid]]
modId="farmersdelight"
type="required"
versionRange="*"
```
## 2. Main Class Entrypoint

Initialize the library within your main mod constructor using `DelightAddon`. This handles the registry and creative tab setup.

```java
@Mod("mymod")
public class MyMod {
    public MyMod(IEventBus bus, ModContainer container) {
        var addon = DelightAddon.create("mymod", bus)
            .withCreativeTab("My Mod", () -> new ItemStack(Items.BREAD));
        // Registry logic continues here
    }
}
```
## 3. Creating Knives

You can register basic tools or customize combat stats and attributes.

```java
// Basic knife
addon.knife("copper_knife", Tiers.STONE).build();

// Specialized knife
addon.knife("netherite_knife", Tiers.NETHERITE)
    .attackDamage(1.0f)
    .attackSpeed(-1.8f)
    .fireResistant()
    .build();
```
## 5. Creating Food

The API provides methods for standard foods and bowl-based meals with Farmer's Delight effects.

```java
// Standard snack
addon.food("fried_egg").nutrition(4).saturation(0.4f).fast().build();

// Heavy meal with Nourishment effect
addon.food("beef_stew")
    .nutrition(12).saturation(0.8f)
    .bowlFood()
    .withNourishment(FoodDuration.MEDIUM)
    .build();
```
## 6. Creating Cabinets

Cabinets are storage blocks. Use the `.recipe` block to define their crafting pattern directly in the registry call.

```java
addon.cabinet("spruce_cabinet")
    .recipe(b -> b.grid("SSS", "T T", "SSS")
                  .define('S', "minecraft:spruce_slab")
                  .define('T', "minecraft:spruce_trapdoor"))
    .build();
```
## 7. Creating Placeable Food Items

For items like pies that can be placed as blocks and sliced, register the slice first.

```java
addon.food("cherry_pie_slice").nutrition(3).saturation(0.3f).fast().build();
addon.placeableFood("cherry_pie").asPie("cherry_pie_slice").build();
```
## 8. Creating Crops

Register crops with custom growth stages and food properties in a single line.

```java
// Basic crop
addon.crop("corn").build();

// Edible crop with specific nutrition
addon.crop("tomato").asFood(2, 0.3f).build();

// Crop where the seed and item are identical (e.g., Onions)
addon.crop("onion").asFood(1, 0.1f).seedIsItem().build();
```
## 9. Adding Recipes

The library supports Cooking Pot and Crafting Table recipes.

**Cooking Pot:**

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
**Shapeless Crafting:**

```java
addon.shapelessRecipe("example_item")
    .addIngredient("minecraft:apple")
    .addTagIngredient("forge:seeds")
    .result("mymod:apple_with_seeds", 2)
    .build();
```
## 10. Creating Crates and Bags

Register storage blocks for compression. Crates require tools, while bags can be broken instantly.

```java
addon.crate("tomato_crate")
    .recipe(b -> b.grid("###", "###", "###").define('#', "mymod:tomato"))
    .build();
```

## 11. Generating Files

Delight Lib automates the creation of models, loot tables, and translations through DataGen. Run `gradlew runData` in your terminal to synchronize these files.
The generated files are output to `src/generated/resources`. Do not manually edit files in this directory, as they are overwritten during each generation. Assets such as PNG textures should be placed in `src/main/resources/assets/[modid]/textures/`.
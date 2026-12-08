# Entity, Fluid, Menu, MobEffect, Potion & Sound Builders (`Entity` / `Fluid` / `Menu` etc.)

<BranchContextCard branch="26.4" />

This page covers `module.registrum`'s specialized builders and `RegistryEntry` subclasses for entities (`EntityBuilder`), fluids (`FluidBuilder`), container menus (`MenuBuilder`), mob effects (`MobEffectBuilder`), potions (`PotionBuilder`), sound events (`SoundEventBuilder`), game events (`GameEventBuilder`), and datapack load conditions (`ConditionBuilder`).

---

## 1. Entity Builder (`EntityBuilder` & `EntityEntry`)

### 1. Core Features

`EntityBuilder<T, P>` unifies `EntityType.Builder` configuration, mob base attributes (`EntityAttributeCreationEvent`), natural spawn placements (`RegisterSpawnPlacementsEvent`), client entity renderers (`ClientRegistries.ENTITY_RENDERER`), entity loot tables, and entity tags into a single fluent chain.

### 2. Code Example

```java
package com.example.mymod.init;

import com.example.mymod.MyMod;
import com.example.mymod.client.renderer.StoneGolemRenderer;
import com.example.mymod.entity.StoneGolemEntity;
import dev.anvilcraft.lib.v2.registrum.util.entry.EntityEntry;
import net.minecraft.tags.EntityTypeTags;
import net.minecraft.world.entity.MobCategory;
import net.minecraft.world.entity.SpawnPlacementTypes;
import net.minecraft.world.level.levelgen.Heightmap;
import net.neoforged.neoforge.event.entity.RegisterSpawnPlacementsEvent;

public final class ModEntities {
    public static final EntityEntry<StoneGolemEntity> STONE_GOLEM = MyMod.REGISTRUM
        .entity("stone_golem", StoneGolemEntity::new, MobCategory.MONSTER)
        .properties(b -> b.sized(1.4F, 2.7F).clientTrackingRange(10))
        .attributes(StoneGolemEntity::createAttributes)
        .spawnPlacement(
            SpawnPlacementTypes.ON_GROUND,
            Heightmap.Types.MOTION_BLOCKING_NO_LEAVES,
            StoneGolemEntity::checkSpawnRules,
            RegisterSpawnPlacementsEvent.Operation.REPLACE
        )
        .renderer(() -> StoneGolemRenderer::new)
        .tag(EntityTypeTags.FALL_DAMAGE_IMMUNE)
        .lang("Stone Golem")
        .register();
}
```

### 3. `EntityBuilder<T, P>` & `EntityEntry<T>` API Table

| Class | Method Signatures | Description & Constraints |
| :--- | :--- | :--- |
| `EntityBuilder<T, P>` | • `properties(NonNullConsumer<EntityType.Builder<T>>)`<br>• `renderer(NonNullSupplier<NonNullFunction<EntityRendererProvider.Context, EntityRenderer<? super T, ?>>>)`<br>• `attributes(Supplier<AttributeSupplier.Builder>)`<br>• `spawnPlacement(SpawnPlacementType, Heightmap.Types, SpawnPredicate<T>, RegisterSpawnPlacementsEvent.Operation)`<br>• `defaultLang()` / `lang(String)`<br>• `loot(NonNullBiConsumer<RegistrumEntityLootTables, EntityType<T>>)`<br>• `tag(TagKey<EntityType<?>>...)`<br>• `EntityEntry<T> register()` | • `attributes` and `spawnPlacement` may **each be called at most once** per builder; calling twice throws `IllegalStateException`.<br>• `renderer(...)` registers the `EntityRendererProvider` into `ClientRegistries.ENTITY_RENDERER` on the physical client.<br>• `createEntry()` automatically calls `builder.build(getResourceKey())` to inject the 26.4 entity resource key. |
| `EntityEntry<T>` | • `public @Nullable T create(Level world, EntitySpawnReason reason)`<br>• `public boolean is(Entity t)`<br>• `public static <T extends Entity> EntityEntry<T> cast(RegistryEntry<EntityType<?>, EntityType<T>> entry)` | Entity registry entry wrapper. |

---

## 2. Fluid Builder (`FluidBuilder` & `FluidEntry`)

### 1. Three-in-One Registration Mechanism (NeoForge 26.4 Single-Fluid Model)

In Minecraft 26.4 / NeoForge 26.4, fluids use a single-fluid model (`BaseFlowingFluid(Fluid.Properties, @Nullable Supplier<? extends LiquidBlock>)`), with no separate flowing/source fluid split or `FluidType` registry entry. Registering a complete fluid via `FluidBuilder` registers 3 objects together by default:
1. **Fluid Instance (`BaseFlowingFluid`)**: registered directly as `<name>` (`FluidBuilder`'s primary entry);
2. **Fluid Block (`LiquidBlock`)**: registered as `<name>` (`defaultBlock()` enabled by default; call `.noBlock()` if not needed);
3. **Bucket Item (`BucketItem`)**: registered as `<name>_bucket` (`defaultBucket()` enabled by default; call `.noBucket()` if not needed).

Additionally, for the client fluid model system (`RegisterFluidModelsEvent`) and client extensions (`RegisterClientExtensionsEvent`), `FluidBuilder` provides `.fluidModel(stillTexture, flowingTexture)` / `.fluidModel(Supplier<Supplier<DefaultFluidModel>>)` to register `FluidModel.Unbaked` automatically, and `.clientExtension(...)` accepting `IClientFluidExtensions`.

### 2. Code Example

```java
package com.example.mymod.init;

import com.example.mymod.MyMod;
import dev.anvilcraft.lib.v2.registrum.util.entry.FluidEntry;
import net.minecraft.resources.Identifier;
import net.minecraft.tags.FluidTags;
import net.neoforged.neoforge.fluids.BaseFlowingFluid;

public final class ModFluids {
    public static final FluidEntry<BaseFlowingFluid> MOLTEN_COPPER = MyMod.REGISTRUM
        .fluid(
            "molten_copper",
            Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "block/molten_copper_still"),
            Identifier.fromNamespaceAndPath(MyMod.MOD_ID, "block/molten_copper_flow")
        )
        .properties(props -> props.lightEmission(15).explosionResistance(100.0F).applyExtendedLavaProperties())
        .tag(FluidTags.LAVA)
        // Enter child ItemBuilder to customize the bucket item, then .build() back to FluidBuilder
        .bucket()
            .burnTime(20000)
            .build()
        .lang("Molten Copper")
        .register();
}
```

### 3. `FluidBuilder<T, P>` & `FluidEntry<T>` API Table

| Class | Method Signatures | Description |
| :--- | :--- | :--- |
| `FluidBuilder<T, P>` | • `FluidFactory<T extends BaseFlowingFluid>`: `T create(Fluid.Properties properties, @Nullable Supplier<? extends LiquidBlock> block)`<br>• `properties(NonNullConsumer<Fluid.Properties>)`<br>• `fluidModel(Identifier stillTexture, Identifier flowingTexture)` / `fluidModel(NonNullSupplier<Supplier<DefaultFluidModel>>)`<br>• `clientExtension(NonNullSupplier<Supplier<IClientFluidExtensions>>)`<br>• `defaultBlock()` / `block()` / `block(NonNullBiFunction<T, BlockBehaviour.Properties, ? extends B>)` / `noBlock()`<br>• `defaultBucket()` / `bucket()` / `bucket(NonNullBiFunction<T, Item.Properties, ? extends I>)` / `noBucket()`<br>• `tag(TagKey<Fluid>...)` / `removeTag(TagKey<Fluid>...)`<br>• `defaultLang()` / `lang(String)`<br>• `FluidEntry<T> register()` | • Internal record `DefaultFluidModel(Identifier stillTexture, boolean stillTranslucent, Identifier flowingTexture, boolean flowingTranslucent, @Nullable Identifier overlayTexture, boolean overlayTranslucent, @Nullable FluidTintSource fluidTintSource)`.<br>• Calling `aliasFrom(oldBaseId)` registers aliases on `Registries.FLUID` for `<old>` and legacy `flowing_<old>`, as well as `LiquidBlock` and `<old>_bucket` if created. |
| `FluidEntry<T>` | • `@Deprecated(forRemoval = true) <S extends BaseFlowingFluid> S getSource()` (compatibility bridge returning `(S) get()`)<br>• `<B extends Block> Optional<B> getBlock()`<br>• `<I extends Item> Optional<I> getBucket()` (resolved via `BuiltInRegistries.ITEM.getOptional(get().getBucket())`)<br>• `<R> boolean is(R entry)` (delegates to `super.is(entry)`) | Fluid registry entry wrapper. |

---

## 3. Menu Builder (`MenuBuilder` & `MenuEntry`)

### 1. Core Features & Code Example

`MenuBuilder<T, S, P>` uses `IMenuTypeExtension.create` to create a `MenuType<T>` supporting an optional network buffer (`RegistryFriendlyByteBuf`), and automatically registers `MenuScreens.ScreenConstructor` into `ClientRegistries.MENU_SCREEN` on the physical client to bind the menu to its `Screen`.

```java
package com.example.mymod.init;

import com.example.mymod.MyMod;
import com.example.mymod.client.screen.CrusherScreen;
import com.example.mymod.menu.CrusherMenu;
import dev.anvilcraft.lib.v2.registrum.util.entry.MenuEntry;

public final class ModMenus {
    public static final MenuEntry<CrusherMenu> CRUSHER_MENU = MyMod.REGISTRUM
        .menu(
            "crusher",
            // ForgeMenuFactory: (type, windowId, inv, buf) -> ...
            CrusherMenu::new,
            () -> CrusherScreen::new
        )
        .register();
}
```

### 2. `MenuBuilder` & `MenuEntry` API Table

| Class | Interface / Method Signatures | Description |
| :--- | :--- | :--- |
| `MenuBuilder<T, S, P>` | • `MenuFactory<T>`: `T create(MenuType<T> type, int windowId, Inventory inv)`<br>• `ForgeMenuFactory<T>`: `T create(MenuType<T> type, int windowId, Inventory inv, @Nullable RegistryFriendlyByteBuf buffer)`<br>• `ScreenFactory<M, T>`: `T create(M menu, Inventory inv, Component displayName)`<br>• `MenuEntry<T> register()` | Accepts `MenuFactory` or `ForgeMenuFactory` and a client-safe `NonNullSupplier<ScreenFactory<T, S>>`. |
| `MenuEntry<T>` | • `T create(int windowId, Inventory playerInv)`<br>• `MenuConstructor asProvider()`<br>• `void open(ServerPlayer player, Component displayName)`<br>• `void open(ServerPlayer player, Component displayName, Consumer<RegistryFriendlyByteBuf> extraData)`<br>• `void open(ServerPlayer player, Component displayName, MenuConstructor provider)`<br>• `void open(ServerPlayer player, Component displayName, MenuConstructor provider, Consumer<RegistryFriendlyByteBuf> extraData)` | Menu registry entry wrapper with convenience helpers to open the menu for a `ServerPlayer` on the server and write extra `RegistryFriendlyByteBuf` data. |

---

## 4. MobEffect, Potion, SoundEvent, GameEvent & Condition Builders

All 5 lightweight specialized builders below can be started directly via the matching method on `REGISTRUM`:

| Builder & Return Entry | `REGISTRUM` Entry Method Signature | Description & Entry-Specific Methods |
| :--- | :--- | :--- |
| **`MobEffectBuilder<T, P>`**<br>→ `MobEffectEntry<T>` | `REGISTRUM.mobEffect(String name, NonNullSupplier<T> supplier)` | Registers a status effect to `Registries.MOB_EFFECT`. `MobEffectEntry<T>` extends `RegistryEntry<MobEffect, T>`. |
| **`PotionBuilder<P>`**<br>→ `PotionEntry` | `REGISTRUM.potion(String name, MobEffectInstance... effects)` | Extends `SelfBuilder`; registers `new Potion(modid + ":" + name, effects)` to `Registries.POTION`. |
| **`SoundEventBuilder<P>`**<br>→ `SoundEventEntry` | • `REGISTRUM.soundEvent(String name)` (calls `SoundEvent.createVariableRangeEvent`)<br>• `REGISTRUM.soundEvent(String name, float fixedRange)` (calls `SoundEvent.createFixedRangeEvent`) | Extends `SelfBuilder`; registers a sound event to `Registries.SOUND_EVENT`. |
| **`GameEventBuilder<P>`**<br>→ `GameEventEntry` | `REGISTRUM.gameEvent(String name, int notificationRadius)` | Registers a sculk sensor game event `new GameEvent(radius)` with notification radius `notificationRadius` to `Registries.GAME_EVENT`. |
| **`ConditionBuilder<T, P>`**<br>→ `ConditionEntry<T>` | `REGISTRUM.condition(String name, MapCodec<T> codec)` | Registers a custom datapack load condition `ICondition` `MapCodec<T>` to `NeoForgeRegistries.Keys.CONDITION_CODECS`. |

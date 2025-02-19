## Static imports

The entire library is based on static interface builder patterns, making it easier to use with static imports:

```java
import static cz.jeme.advancium.CustomAdvancement.advancement;
import static cz.jeme.advancium.CustomAdvancementDisplay.display;
import static cz.jeme.advancium.CustomAdvancementRewards.rewards;
import static cz.jeme.advancium.CustomAdvancementTab.tab;
```

These imports will be used throughout the examples in this wiki.

## Creating a custom advancement

This example creates a custom advancement with a Minecraft advancement as its parent:

```java
public static final CustomAdvancement OBTAIN_LAPIS = advancement(new NamespacedKey(PLUGIN, "story/obtain_lapis"))
        .display(display() // Set the display properties
                .icon(Material.LAPIS_LAZULI)
                .title(Component.text("Diamonds! Oh wait..."))
                .description(Component.text("Not quite the diamonds you were looking for..."))
        )
        .requirements("obtain_lapis") // Set the required criteria
        // Add an event handler to award the criteria
        .on(PlayerInventorySlotChangeEvent.class, (event, advancement) -> {
            final ItemStack newItem = event.getNewItemStack();
            if (newItem.getType() == Material.LAPIS_LAZULI) {
                advancement.progress(event.getPlayer()).awardCriteria("obtain_lapis");
            }
        })
        .rewards(rewards()
                .experience(100) // Reward the player with 100 XP
        )
        .buildAndBindToBukkit("minecraft:story/iron_tools", PLUGIN); // Set parent advancement
```

The advancement is placed after "Isn't It Iron Pick" (`minecraft:story/iron_tools`).
![image](https://github.com/user-attachments/assets/2988df4a-880e-4bb3-9475-2c2f9d23fd91)
> [!TIP]
> You can find a list of Minecraft advancements with their resource
> locations [on the Minecraft wiki](https://minecraft.wiki/w/Advancement#List_of_advancements).

## Creating a custom advancement tab

Advancements can be grouped into tabs. This example creates a custom `Riches` advancement tab:

```java
public static final CustomAdvancementTab RICHES = tab(PLUGIN)
        .root(advancement(new NamespacedKey(PLUGIN, "riches/root"))
                .display(display() // The display propertis of the root advancement are also used for the tab
                        .title(MiniMessage.miniMessage().deserialize("<red><bold>Riches!"))
                        .description(Component.text("Obtain an enchanted item"))
                        .icon(ItemStack.of(Material.DIAMOND_SWORD), item -> {
                            item.addEnchantment(Enchantment.SHARPNESS, 1); // Make the sword glow
                        })
                )
                .requirements("obtain_enchanted_item")
                .on(PlayerInventorySlotChangeEvent.class, (event, advancement) -> {
                    final ItemStack newItem = event.getNewItemStack();
                    if (!newItem.getEnchantments().isEmpty()) {
                        advancement.progress(event.getPlayer()).awardCriteria("obtain_enchanted_item");
                    }
                })
        )
        .background("textures/misc/enchanted_glint_item.png") // Custom background
        .buildAndLoad(); // Load tab onto the server
```

The newly created tab with its root advancement:
![image](https://github.com/user-attachments/assets/cd03db23-122d-456a-81eb-e5c7a3ac465c)

> [!TIP]
> You can use [Adventure](https://docs.advntr.dev/)'s
> [MiniMessage format](https://docs.advntr.dev/minimessage/format.html) to add some color to your titles and
> descriptions (as shown in the example above).

## Creating an advancement with multiple criteria

This example creates a custom advancement with multiple parts that must be completed before the advancement is awarded.
This newly created advancement is then added to the custom tab created in the previous step.

```java
public static final CustomAdvancement OBTAIN_HOES = advancement(new NamespacedKey(PLUGIN, "riches/obtain_hoes"))
        .display(display()
                .title(Component.text("True farmer"))
                .description(Component.text("Acquire all hoes in the game"))
                .icon(Material.DIAMOND_HOE)
                // You can also set the frame of the advancement:
                // TASK, GOAL or a CHALLENGE (sorted in ascending order of difficulty)
                .frame(CustomAdvancementDisplay.Frame.CHALLENGE)
        )
        // Multiple criteria create the parts of this task
        .requirements("obtain_wooden_hoe", "obtain_stone_hoe", "obtain_golden_hoe", "obtain_iron_hoe", "obtain_diamond_hoe", "obtain_netherite_hoe")
        // Uncommenting the line below would change this progress to "get any hoe" instead
        // .requirements(Set.of(Set.of("obtain_wooden_hoe", "obtain_stone_hoe", "obtain_golden_hoe", "obtain_iron_hoe", "obtain_diamond_hoe", "obtain_netherite_hoe")))
        .on(PlayerInventorySlotChangeEvent.class, (event, advancement) -> {
            final AdvancementProgress progress = advancement.progress(event.getPlayer());
            switch (event.getNewItemStack().getType()) {
                case WOODEN_HOE -> progress.awardCriteria("obtain_wooden_hoe");
                case STONE_HOE -> progress.awardCriteria("obtain_stone_hoe");
                case GOLDEN_HOE -> progress.awardCriteria("obtain_golden_hoe");
                case IRON_HOE -> progress.awardCriteria("obtain_iron_hoe");
                case DIAMOND_HOE -> progress.awardCriteria("obtain_diamond_hoe");
                case NETHERITE_HOE -> progress.awardCriteria("obtain_netherite_hoe");
            }
        })
        .rewards(rewards()
                .experience(100)
                .addLoot(ItemStack.of(Material.COMPOSTER, 3)) // Give the player 3 composters as a reward
        )
        .buildAndBindTo(RICHES); // Attach to the "Riches" tab's root advancement
```

This is how the advancement looks like in game:
![image](https://github.com/user-attachments/assets/53dc87ad-45cd-46f7-baf4-bd6f35f00753)
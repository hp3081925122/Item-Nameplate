# Default Rules

[中文](Default-Rules)

The default `item_nameplate_rules/minecraft.json` contains these rules when it is generated for the first time. Existing user files are never overwritten.

| Target | Match method | Text source | Result |
| --- | --- | --- | --- |
| Enchanted books | `minecraft:enchanted_book` | First enchantment in the `stored_enchantments` component | Localized enchantment name. |
| Spawn eggs | `SpawnEggItem` class | Item name | Removes “Spawn Egg”. |
| Regular, splash, and lingering potions | Three vanilla item IDs | Item name | Removes potion-form wording and handles common Chinese and English effects. |
| Smithing upgrade templates | `item_nameplate:smithing_templates` tag | Item name | Displays the specific upgrade name. |
| All smithing templates | `SmithingTemplateItem` class | Item name | Displays the specific upgrade or trim name. |
| Armor trim templates | `item_nameplate:trim_templates` tag | Item name | Displays the specific trim name. |
| Tipped arrows | `minecraft:tipped_arrow` | Item name | Removes “Arrow of” and matching Chinese wording. |

The smithing upgrade tag rule has priority `10`; the all-template class rule has priority `9`. Therefore, an item matching both uses the tag rule first.

In 26.1.2, a smithing template's item name already identifies the upgrade or trim, while tooltip line 2 says only "Smithing Template". Existing default template rules that read tooltip line 2 are automatically converted to `item_name` when loaded. Other settings are preserved, and configuration files are not overwritten.

26.1.2 no longer provides the `minecraft:trim_templates` tag. Default rules use `item_nameplate:trim_templates`, which contains all 18 vanilla trim templates. Existing rule targets are converted when loaded, and any members added to the old tag by mods or data packs remain included in the new tag.

Default text removals and replacements include both Simplified Chinese and English. Add your own `remove_text` or `replace` values for other languages.

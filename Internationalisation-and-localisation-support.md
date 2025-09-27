If you are contributing something that involves [/kubejs/startup_scripts/](https://github.com/Laskyyy/Create-Astral/blob/Astral-Experimental/kubejs/startup_scripts/), or you're making something that displays something in-game as readable text, e.g. quests or custom events in a server script, then this section is applicable to you.

Internationalisation (also known as i18n for short) is a system that uses **language keys** to allow for translation of the game to any language without requiring an entirely new modpack for each supported language. The term for providing support for a specific language using the already-established i18n foundation is called **localisation** (also known as l10n).

As you can imagine this is very important for accessibility for players around the world, so this repository requires that as much as possible is done to support the i18n effort.

## Enabling internationalisation in your contributions

Here's an [example](https://github.com/Laskyyy/Create-Astral/pull/389) of changing the added tooltip and some other text to a language key. For adding a new item/block/fluid, the naming of the key in the language file needs to follow these rules.

To name keys in the [lang file](https://github.com/Laskyyy/Create-Astral/blob/Astral-Experimental/kubejs/assets/createastral/lang/en_us.json) correctly, you need to use the **prefix** (`item/block/fluid`) + the **namespace** of mod (such as `kubejs`,`create_astral`) + the **ID** of item/block/fluid. For values, it's the **displayed name** instead of translation keys. Here is an example:

```json
{
  "item.createastral.crushed_raw_desh": "Crushed Raw Desh",
  "block.kubejs.fragile_sheet_block": "Fragile Sheet Block",
  "fluid.kubejs.molten_calorite": "Calorite"
}
```

For other texts in JavaScript, you should use [text components](https://wiki.latvian.dev/books/kubejs-legacy/page/components-kubejs-and-you). Here is an [example](https://github.com/Laskyyy/Create-Astral/blob/Astral-Experimental/kubejs/startup_scripts/tooltip/minecraft.js#L65).

Here are the files where language keys are assigned a translated text value:

- [Main lang file for most assets](https://github.com/Laskyyy/Create-Astral/blob/Astral-Experimental/kubejs/assets/createastral/lang/en_us.json)
- [Lang file for custom create ponder guides](https://github.com/Laskyyy/Create-Astral/blob/Astral-Experimental/kubejs/assets/ponderjs_generated/lang/en_us.json)
- [Lang file for custom menu texts](https://github.com/Laskyyy/Create-Astral/blob/Astral-Experimental/config/fancymenu/custom_locals/astralmenu/en_us.local)

You MUST assign a text value for lang keys in the en_us local file before any other language. The en_us file is used as a fallback if a translation doesn't exist for a given language. Otherwise, your text will appear as an i18n lang key in-game!
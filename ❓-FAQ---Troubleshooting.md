## 📖 Overview

This page covers common issues and frequently asked questions when creating or using Dialogue Expander content packs.

---

## ⚠ Common Issues

### 1. My JSON file won’t load

* **Cause**: Invalid JSON formatting.
* **Fix**: Dialogue Expander uses lenient parsing (comments and trailing commas are allowed), but make sure braces and quotes are correct.
* **Tip**: Use a JSON validator to check your file.

### 2. Dialogue conditions don’t trigger

* **Cause**: Wrong condition keys or values.
* **Fix**: Verify you are using supported [Condition Keys](https://github.com/Sleepingoff/DialogueExpander/wiki/%F0%9F%94%91-Condition-Keys-Reference). Remember: all conditions are **AND** combined.

### 3. Events are not running

* **Cause**: Conflicting events at the same heart level.
* **Fix**: Each heart level should only have **one event per cycle**. If duplicates exist, the mod will log a warning.

### 4. NPC shows wrong relationship status

* **Cause**: Multiplayer or forced state mismatch.
* **Fix**: Check your GMCM configuration. If another player has married the NPC, you may see a “Cannot Marry” status in your game.

### 5. Hearts reset unexpectedly

* **Cause**: Debug/forced heart values in GMCM.
* **Fix**: Disable or reset debug options to allow natural progression.

---

## ❓ Frequently Asked Questions

### Q: Do I need both `N.json` and `N_event.json`?

A: No, you can include either or both. However, if a cycle has no `N.json`, that NPC will simply have no dialogues during that cycle. You may still define only events (`N_event.json`) if you wish.

### Q: Can I use comments inside JSON?

A: Yes. Dialogue Expander supports lenient parsing with `// comments` and trailing commas.

### Q: Can I support multiple languages?

A: Yes. Use `i18n/{lang}.json` files for translations. Default language is Korean, with English fallback.

### Q: Can conditions be OR instead of AND?

A: Not currently. All conditions are combined as **AND**. (Future versions may support OR logic.)

### Q: What happens if I remove a Content Pack?

A: The game will simply skip loading it. No save corruption will occur.

---

## 🛠 Debugging Tips

* Always check the **SMAPI console log** for warnings or errors.
* Look for `[DialogueExpander]` messages when troubleshooting.
* Use GMCM options to test heart levels and states quickly.


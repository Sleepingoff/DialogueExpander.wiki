## 📖 Overview

Condition keys are used in both **Dialogue** and **Event** files to control when a line or event should appear.
Each key checks specific game state values such as weather, date, items, or player progress.

All conditions are treated as **AND** (all must be true).

---

## 📂 Supported Keys

| Key   | Full Name | Description                    | Example Values                      |
| ----- | --------- | ------------------------------ | ----------------------------------- |
| `w`   | weather   | Weather condition              | `"Sunny"`, `"Rainy"`, `"Snow"`      |
| `t`   | time      | Time range (24h, no `:`)       | `"900-1200"`                        |
| `l`   | location  | NPC/player location            | `"Town"`, `"Beach"`                 |
| `d`   | date      | Date or day of week            | `"spring_15"`, `"Mon"`              |
| `i`   | item      | Required item(s)               | `458`, `[458,460]`                  |
| `f`   | flag      | Quest/mail/recipe/boolean flag | `"mail.clubCard"`, `"recipe.Pizza"` |
| `e`   | event     | Event completion check         | `"1001"`, `"!1002"`                 |
| `rel` | relation  | Relationship condition         | `{ "spouse": "Abigail" }`           |

---

## ⚙ Flag Details

Flags support multiple categories:

* **Mail** → `mail.{id}` (e.g. `"mail.clubCard"`)
* **Event** → `event.{id}` (e.g. `"event.1001"`)
* **Special Orders** → `order.{id}` (active), `orderdone.{id}` (completed)
* **Recipes** → `recipe.{name}` (cooking), `craft.{name}` (crafting)
* **Keys** → `bool.RustyKey`, `bool.SkullKey`, `bool.TownKey`

👉 Prefix with **`!`** to invert the condition.
Example: `"!mail.clubCard"` means the player has **not** received that mail.

---

## 📝 Examples

### Dialogue with weather condition
```json
{
 "Rain always makes me feel a little gloomy.": {
  "w": "Rainy"
 }
}
```
### Dialogue with multiple conditions
```json
{
 "The spring festival is today! Let's go together.": {
  "d": "spring\_15",
  "l": "Town"
 }
}
```
### Event requiring a special order completion
```json
{
 "8": {
  "2001": {
  "event": "playMusic townTheme/end",
  "f": "orderdone.CommunityCleanup"
  }
 }
}
```

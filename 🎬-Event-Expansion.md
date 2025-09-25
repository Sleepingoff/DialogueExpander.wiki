## 📖 Overview

Event files are stored inside the **`states` folder** of each NPC, alongside dialogue files.
They follow the naming format **`N_event.json`**, where **N** is the cycle number.

---

## 📂 File Naming

* **`N_event.json`** → Event file for cycle **N**
* Example:

  * `0_event.json` → Cycle 0 events
  * `1_event.json` → Cycle 1 events

---

## 📝 File Structure

### Basic Example (`0_event.json`)
```json
{
 "events": {
  "4": {
   "1001": {
    "event": "playMusic wedding/warp farmer 10 15/strings intro/strings react/end",
    "strings": {
      "intro": "Abigail: Today is such a special day for us!",
      "react": "Player: This is a moment I'll never forget."
    },
   "d": "spring_15",
   "l": "Town",
   "t": "900-1200",
   "w": "Sunny"
   }
  }
 }
}
```
### Rules

* **Heart Level** → Key that groups events by friendship level (e.g. `"4"`)
* **Event ID** → Unique identifier for the event (e.g. `"1001"`)
* **event** → Event script string, using standard Stardew Valley event commands
* **strings** → Dialogue text replacements inside the event script
* **conditions** → Event restrictions (date, time, weather, etc.)

---

## ⚙ Supported Condition Keys

Event files use the same condition keys as dialogue files. Examples:

* `d` → Date (e.g. `"spring_15"`)
* `l` → Location (e.g. `"Town"`)
* `t` → Time range (e.g. `"900-1200"`)
* `w` → Weather (e.g. `"Sunny"`, `"Rainy"`)
* `f` → Flag (e.g. `"mail.clubCard"`)
* `e` → Event completion (e.g. `"1001"`, `"!1002"`)

👉 All conditions are treated as **AND** (all must be true).

---

## ⚠ Notes

* If multiple events are defined at the same heart level, the mod will log a **conflict warning**.
* Use `strings` to separate dialogue text from the event script for easier localization.

---

## 🔗 Next Steps

* [[Dialogue States Guide]
* [[Condition Keys Reference]
* [[Relationship Cycle]
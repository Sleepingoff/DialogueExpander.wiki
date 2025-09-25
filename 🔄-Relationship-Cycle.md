## 📖 Overview

NPCs follow a relationship cycle that controls how their dialogues and events evolve as the player’s relationship progresses.
Each state represents a stage of the relationship (e.g., Dating, Married, Divorced).

Dialogues and events are grouped by **cycle number** and **relationship state**.

---

## 📂 States

The following states are supported:

* **Default** → Base state, before any relationship begins
* **Dating** → After giving a bouquet (item 458)
* **Married** → After giving the mermaid pendant (item 460)
* **Divorced** → After divorce in-game
* **Breakup** → After giving a wilted bouquet (item 277)
* **FinalBreakup** → Permanent separation (end state)

---

## 📈 State Transitions

```
Default → Dating → Married → Divorced → Breakup → FinalBreakup
```

### Transition Rules

* **Bouquet (458)** → Moves NPC from **Default → Dating** (requires 8 hearts)
* **Wilted Bouquet (277)** → Moves NPC from **Dating → Breakup**
* **Mermaid Pendant (460)** → Moves NPC from **Dating → Married** (requires raw 16 hearts)
* **Divorce** → Moves NPC from **Married → Divorced**
* **Final Breakup** → Moves NPC from **Married → FinalBreakup** (irreversible)

---

## 💖 Heart Calculation

Hearts are tracked as **relative hearts** depending on the relationship state.

| State        | Heart Adjustment       | Notes                       |
| ------------ | ---------------------- | --------------------------- |
| Default      | Raw hearts (0–10)      | Standard progression        |
| Dating       | Raw hearts − 10        | Starts at 4 relative hearts |
| Married      | Raw hearts − 20        | Starts at 4 relative hearts |
| Divorced     | Raw hearts − 30        | Max 10 relative hearts      |
| Breakup      | Raw hearts − 40        | Max 10 relative hearts      |
| FinalBreakup | Raw hearts (unchanged) | Permanent state             |

* Minimum = 0 hearts
* Maximum = 10 hearts
* Dating and Married always begin at **4 relative hearts** for stability.

---

## 📝 Example

If the player has **16 raw hearts** with an NPC:

* In **Default state**, relative = 10
* In **Dating state**, relative = 6 (16 − 10)
* In **Married state**, relative = 4 (always starts at minimum 4)

## 📖 Overview

Dialogue files are stored inside the states folder of each NPC.
Each file represents a cycle (0.json, 1.json, etc.), and defines dialogues based on heart levels and conditions.

## 📂 File Naming

N.json → Dialogue file for cycle N

Example:

`0.json` → Cycle 0 dialogues

`1.json` → Cycle 1 dialogues

## 📝 File Structure
### Basic Example (0.json)
```json
{
 "default": [
  "You look happy today!",
  "Isn't it great to enjoy the sunshine?"
 ],
  "I love watching the rain from my window.": {
  "w": "Rainy"
 }
}
```
### Rules

Key → Heart level (e.g. "0", "2", "4")

Value → Dialogue definition

String → A single dialogue line

Array → Multiple options, randomly chosen

Object → Conditional dialogue

## ⚙ Conditional Dialogues

Conditional dialogues are written as objects.
Use supported condition keys (see Condition Keys
).

Example with weather condition
```json
{
 "It's a beautiful day outside, isn't it?": {
   "w": "Sunny"
  }
}
```
Example with multiple conditions
```json
{
 "The spring festival is today! Let's go together.": {
  "d": "spring_15",
  "l": "Town"
 }
}
```
👉 All conditions are treated as AND (all must be true).

### 🎲 Randomization

If you want multiple dialogue options at the same heart level:
```json
{
 "default": [
  "I feel great today!",
  "The weather makes me smile.",
  "I had a good dream last night."
 ]
}
```
One of the lines will be picked randomly.

## 🔗 Next Steps

Event Expansion Guide

Condition Keys Reference

Relationship Cycle
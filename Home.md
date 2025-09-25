# 📖 Dialogue Expander
## 📝 Overview

Dialogue Expander is a Stardew Valley mod that allows NPC dialogues and events to be expanded based on conditions, relationship states, and cycles.

✅ Supports dialogues/events by relationship state (Dating, Married, Divorced, etc.)

✅ Branches based on heart levels

✅ Handles conditions such as date, weather, items, and event completion

✅ Content Pack system lets modders easily extend NPC stories

With this mod, modders can create their own Content Packs to expand NPC dialogue and storylines.

## 📦 Installation

Install [SMAPI](https://smapi.io/)
 4.0 or higher

Download [Dialogue Expander](https://www.nexusmods.com/stardewvalley/mods/37835)

Extract into your Mods folder

Launch the game

## 🗂 Content Pack Structure

Each NPC has a states folder that contains both dialogue and event files.
Events are distinguished with the _event suffix.
```md
ContentPack/
 ├─ content.json
 ├─ assets/
 │   └─ Abigail/
 │       └─ states/
 │            ├─ 0.json          ← Cycle 0 dialogues
 │            ├─ 0_event.json    ← Cycle 0 events
 │            ├─ 1.json
 │            ├─ 1_event.json
 │            └─ ...
```

N.json → Dialogue definitions for cycle N

N_event.json → Event definitions for cycle N

## ⚙ content.json

At the root of each Content Pack, a content.json file is required.
This file specifies which NPC data to load.
```json
{
  "Format": "1.0.0",
  "Changes": [
    {
      "Action": "Load",
      "Target": "Abigail",
      "FromFile": "assets/Abigail/"
    }
  ]
}
```

Format → Must match the mod version or be lower

Action → Currently only "Load" is supported

Target → NPC name

FromFile → Path to the NPC’s data folder

## 🔗 Next Steps

Dialogue States Guide

Event Expansion Guide

Condition Keys Reference

Relationship Cycle
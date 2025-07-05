# 🏆 Achievements

*This page is accurate as of [v1.2.5-Beta](https://github.com/artisdoingstuff/Bubble-Incremental/releases/tag/v1.2.5-beta).*

Achievements in Bubble Incremental are **passive unlocks** that reward you for various forms of progression, such as producing bubbles, buying upgrades, triggering buffs, and more. They are automatically tracked and unlocked — no purchase required.

Once unlocked, achievements can also grant **gameplay-enhancing perks** such as more click power or faster buff spawns.

---

## 🎮 Achievement Features

- 🔓 Automatically unlocks when conditions are met
- 🔒 Locked achievements appear darkened, with **unlock percentage shown**
- 🧪 Includes a `progressValue` tracker to show percentage toward completion
- 🌟 Tracked in the **Achievements tab**, with 30 per page
- 🌠 Unlocks trigger a **slide-in popup** animation
- 🎁 Achievements include **passive perks** that boost gameplay

---

## 📊 Types of Achievements

Achievements are categorized based on what they track:

| Category              | Tracked By                              | Example                                 |
|-----------------------|------------------------------------------|------------------------------------------|
| 💰 `TotalBubbles`     | Your total bubble production             | "Earn 1,000,000 total bubbles"           |
| 🖱️ `Clicks`           | Your total number of clicks              | "Click 10,000 times"                     |
| 🛠️ `UpgradeCount`     | Total count of all upgrades combined     | "Own 100 items total"                    |
| 🧼 `SpecificUpgrade`   | Count of a specific upgrade/item         | "Own 50 Soap"                            |
| 🧪 `BuffTriggered`    | Number of buffs triggered or collected   | "Collect 20 buff bubbles"                |

---

## 🎁 Achievement Perks

Some achievements provide **game-altering bonuses** upon being unlocked. These are called **Perks** and are handled by the in-game `PerkManager`.

### 🔧 Types of Perks

| Perk Type               | Triggered By              | Effect                                |
|-------------------------|---------------------------|----------------------------------------|
| `ClickMultiplier`       | Click-based achievements  | +5% click bubble value per achievement |
| `BPSMultiplier`         | Bubbles/upgrade/milestone | +5–10% BPS depending on category       |
| `BuffSpawnRate`         | Buff-related achievements | +15% faster buff spawns                |

Each time you unlock an eligible achievement, its **perk is applied once** to the global `PerkManager`.

---

## 📈 Progress Value

Each achievement tracks its progress with a `progressValue`:

- While locked, a **percentage bar** is displayed under the icon
- Reaching `progressValue >= unlockThreshold` **unlocks** the achievement
- This lets players see how close they are to earning each achievement

---

## 🔒 Hidden Achievements

Some achievements are marked `isHidden = true`:

- Their names and icons are hidden until unlocked
- They will appear as `"???"`
- Designed for **secrets**, **rare conditions**, or **easter eggs**

---

## ✅ Sample Achievements with Perks

| 🏆 Name           | 🗂️ Type            | 📜 Requirement           | 🎁 Perk Effect         |
|-------------------|--------------------|---------------------------|------------------------|
| Sudsy Start        | SpecificUpgrade    | 10 Soap                   | +5% BPS                |
| Having fun?        | Clicks             | 100 total clicks          | +5% Click Power        |
| Bubble Connoisseur | TotalBubbles       | 1,000,000 total bubbles   | +10% BPS               |
| Ooo Shiny!         | BuffTriggered      | Trigger 1 buff            | +15% Buff Spawn Rate   |

---

## 🔗 Related Pages

- 📦 [[Items]] – Full list of production upgrades  
- 🧱 [[Milestones]] – Threshold-based upgrades that multiply item BPS  
- 🛠️ [[Upgrades]] – Global and milestone-triggered upgrades  
- 🧪 [[Buffs]] – Clickable powerups that grant temporary bonuses  
- ⏱️ [[Bubbles]] – Core gameplay loop and BPS system
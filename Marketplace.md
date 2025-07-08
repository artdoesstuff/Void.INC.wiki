# 🛒 Marketplace

*This page is accurate as of [v1.3.1-Beta](https://github.com/artisdoingstuff/Bubble-Incremental/releases/tag/v1.3.1-beta).*

The **Marketplace** is a feature that allows players to purchase powerful temporary boosts and utilities using bubbles. Unlike permanent upgrades, marketplace items expire after a set duration and often come with limited stock or cooldowns.

---

## 🔧 How It Works

- **Each item has limited stock** that may **restock automatically** or be **manually refilled**.
- Items may have a **cooldown** before they can be used again.
- Some effects are **instant**, while others last for a specific duration.
- Certain items have **dynamic pricing** that scales with your BPS ([Bubbles Per Second](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Bubbles#%EF%B8%8F-bubbles-per-second)).

---

## 🔁 Restocking

| Type           | Details                                                                 |
|----------------|-------------------------------------------------------------------------|
| 🔄 Auto-Restock | Happens over time based on an item’s restock chance                    |
| 🔧 Manual Restock | Spend bubbles to refill an item’s stock if allowed                   |

---

## 🧪 Marketplace Items

| 🏷️ Item Name        | 📝 Effect                                     | ⏳ Duration | 🔄 Restock Chance | 🔧 Manual Restock |
|---------------------|-----------------------------------------------|------------|-------------------|-------------------|
| **Bubble Mania**     | +25% BPS                                      | 30s        | 50%               | Yes (250K B)      |
| **Click Buff Omg?**  | ×2 Click Power                                | 60s        | 50%               | Yes (250K B)      |
| **Buff Radar**       | Doubles buff spawn rate                       | 60s        | 50%               | No                |
| **Random Buff**      | Spawns a random buff immediately              | Instant    | 0.5%              | No                |
| **Chaos Begins.**    | Spawns a Chaos Bubble                         | Instant    | 0.1%              | No                |

---

## 🧠 Notes

- **B** = Bubbles  
- Items like **Random Buff** and **Chaos Begins.** have low restock chances but powerful effects.
- Some items (like *Random Buff*) scale in cost depending on your current BPS.
- Marketplace items do **not stack** if re-purchased while active; you must wait for expiration.

---

## 🔗 Related Pages

- 🧪 [Buffs](Buffs.md) – Details on all buff effects
- 🛠️ [Upgrades](Upgrades.md) – Permanent upgrades for production  
- 🫧 [[Bubbles]] – Understand how bubbles work
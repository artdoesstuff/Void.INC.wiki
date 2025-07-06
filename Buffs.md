## 🧪 Types of Buffs

As of **[v1.3.0-Beta](https://github.com/artisdoingstuff/Bubble-Incremental/releases/tag/v1.3.0-beta)**, *Bubble Incremental* includes four main types of Buffs:

- [🟦 Additive](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Buffs#-additive-buffs)
- [🟨 Multiplicative](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Buffs#-multiplicative-buffs)
- [🎉 Event](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Buffs#-event-buffs)
- [⭐ Special](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Buffs#-special-buffs)

> ⚠️ Some Buffs may also function as **Debuffs** depending on their effect.

---

### 🟦 Additive Buffs
Additive Buffs directly add a flat number of bubbles to your [[Bubbles]] total, rather than modifying your BPS or click production.

---

### 🟨 Multiplicative Buffs
Multiplicative Buffs increase your **[Bubbles per Second (BPS)](https://github.com/artisdoingstuff/Bubble-Incremental/wiki/Bubbles#%EF%B8%8F-bubbles-per-second)** by a percentage or multiplier for a set duration.

---

### 🎉 Event Buffs
These are triggered by other buffs and often combine effects (both additive and multiplicative). They can also spawn bonus bubbles or unique visuals during their active period.

---

### ⭐ Special Buffs
Special Buffs appear only during specific conditions or timed events. Some of these may influence the entire game environment (e.g., weather), and may also act as debuffs.

---

## 🫧 Bubble Buffs

Below is a list of current in-game buffs that originate from **bubble interactions**:

---

### 🫧 Bubble  
**Buff Type**: Multiplicative  
**Effect**: ×2 Multiplier  
**Duration**: 30 seconds  
**Rarity**: 60%

---

### ✨ Golden Bubble (Multiplicative)  
**Buff Type**: Multiplicative  
**Effect**: ×4 Multiplier  
**Duration**: 20 seconds  
**Rarity**: 22%

---

### ✨ Golden Bubble (Additive)  
**Buff Type**: Additive  
**Effect**: `10^log10(Bubbles - 2) × (1–4)` Bubbles added  
**Duration**: Instant  
**Rarity**: 8.0%

---

### 🔥 Bubble Chaos  
**Buff Type**: Event  
**Effect**: ×0.6 Multiplier; spawns additive bubbles rapidly  
**Duration**: 14 seconds  
**Rarity**: 1.0%

---

### ⚡ Bubble Frenzy  
**Buff Type**: Event  
**Effect**: ×1.5 Multiplier; spawns additive bubbles  
**Duration**: 20 seconds  
**Rarity**: 5.0%

---

### 💥 Bubble Mayhem  
**Buff Type**: Event  
**Effect**: ×0.9 Multiplier; spawns additive bubbles  
**Duration**: 20 seconds  
**Rarity**: 2.0%

---

### 🌠 Shooting Bubble Star  
**Buff Type**: Event  
**Effect**: ×5 Multiplier; spawns a Shooting Bubble Star that arcs across the screen  
**Duration**: 10 seconds  
**Rarity**: 2.0%

---

## 🌦️ Weather Cycle Buffs

The Weather System cycles through four different weather conditions, each applying a global buff effect for a limited time:

---

### 🌧️ Bubbly Rain  
**Buff Type**: Special  
**Effect**: ×1.2 Multiplier  
**Duration**: 60–120 seconds

---

### 🚿 Soapy Shower  
**Buff Type**: Special  
**Effect**: ×1.1 Multiplier  
**Duration**: 60–120 seconds

---

### 🌤️ Clear Skies  
**Buff Type**: Special  
**Effect**: Default (no buff/debuff)  
**Duration**: 60–120 seconds

---

### 🌫️ Foamy Fog  
**Buff Type**: Special  
**Effect**: ×0.9 Multiplier; buffs take twice as long to spawn  
**Duration**: 60–120 seconds

---

## 🎲 Other Buffs & Debuffs

These occur randomly or under special conditions during gameplay:

---

### 💸 Bubble Tax  
**Buff Type**: Special  
**Effect**: All costs increase by 25%  
**Duration**: 100 seconds

---

### 🏷️ Bubble Sale  
**Buff Type**: Special  
**Effect**: All costs decrease by 10%  
**Duration**: 20 seconds

---

### 💤 Buff Spawn Rate (Debuff)  
**Buff Type**: Special  
**Effect**: Buffs take twice as long to spawn  
**Duration**: 120 seconds
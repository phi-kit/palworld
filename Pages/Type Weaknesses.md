# Palworld — Type Weaknesses & Element Chart

*Palworld* uses **9 element types** organized around one main five-element cycle and a four-step mythic chain.

---

## Element Strengths, Weaknesses & Resistances

| Element | Strong Against (2x Damage) | Weak Against (Takes 2x Damage) | Resists (Takes 0.5x Damage) |
| --- | --- | --- | --- |
| **Fire** | Grass, Ice | Water | Grass, Ice |
| **Water** | Fire | Electric | Fire |
| **Electric** | Water | Ground | Water |
| **Ground** | Electric | Grass | Electric |
| **Grass** | Ground | Fire | Ground |
| **Ice** | Dragon | Fire | Dragon |
| **Dragon** | Dark | Ice | Dark |
| **Dark** | Neutral | Dragon | Neutral |
| **Neutral** | *None* | Dark | *None* |

---

## Easy Way to Memorize the Chart

The 9 elements split into two simple chains (arrows mean **"beats / deals 2x to"**):

1. **The Elemental Cycle (5-Way Loop):**
   `Fire -> Grass -> Ground -> Electric -> Water -> Fire`
2. **The Mythic Chain (Branches off Fire):**
   `Fire -> Ice -> Dragon -> Dark -> Neutral`

### Key Quirks
- **Fire is the only element with two strengths** (beats both **Grass** and **Ice**).
- **Neutral has no strengths and no resistances**—it deals `1x` neutral damage to everything and is only weak to **Dark**.
- **Unlike Pokémon, Water does NOT beat Ground**, and **Electric does NOT deal 0x to Ground** (it deals `0.5x` resisted damage).

---

## Combat Multipliers & Interactions

- **Super Effective (`2x`):** Shown with bold orange/red damage numbers.
- **Resisted (`0.5x`):** Shown with muted gray damage numbers (every element resists the element(s) it beats).
- **STAB — Same-Type Attack Bonus (`1.2x`):** Pals deal **+20% bonus damage** when using Active Skills that match one of their own element types.
- **Dual-Type Pals:** Multipliers combine multiplicatively across both types:
  - **Canceling out (`2x × 0.5x = 1x`):** For example, a **Water / Ground** Pal takes neutral `1x` damage from Electric attacks (Water is weak to Electric at `2x`, while Ground resists Electric at `0.5x`).
  - **Multiple weaknesses:** A **Dragon / Dark** Pal (such as *Astegon* or *Eidrolon*) is weak to both **Ice** and **Dragon**.
- **Elemental Status Combos:**
  - **Soaked (Water) + Electric:** Wet targets take significantly amplified Electric damage.
  - **Ivy-Clung (Grass) + Fire:** Targets wrapped in vines take bonus Fire damage.
  - **Elemental Mount Conversions:** Certain mount Partner Skills (e.g., *Chillet* -> Dragon, *Univolt* / *Beakon* -> Electric, *Frostallion* -> Ice, *Helzephyr* -> Dark) convert your **player weapon attacks** into that element while mounted, letting guns and bows trigger `2x` elemental weaknesses.

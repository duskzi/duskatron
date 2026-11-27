```
    |`'. |  | {_´´ |../  /\  "|" |  ) .''. |\ |   [_ `\=-='
    |_.' |..| '..} |  \ /''\  |  |''\ '..' | \|   (.....)
```

Duskatron is an overengineered [robocode](https://robowiki.net/) bot. It has around 2000 lines of Java code.

---

**FEATURES:**

Duskatron is split in tree main parts:

- Radar: Tracks enemies' position efficiently across the arena.
- Gun: Duskatron test 3 simultaneous guns and pick up the best for each enemy based on the **virtual score** of that gun: 
  - Linear gun: Predict enemy's next position based on its linear direction.
  - Circular gun: Predict enemy's next position based on its rotation angle.
  - Head-on gun: Shoots directly upon the enemy.
- Wheel: Uses enemies' position to dodge bullets:
  - Minimum Risk Movement wheel: Average enemies' **threat level based** on enemy's life, previous bullet power distance and angle.
  - [Surfer](https://robowiki.net/wiki/Wave_Surfing_Tutorial) wheel: Tracks upcoming bullet waves and average shooter's angle to go left or right around the enemy. Used when there's only **one** enemy left in the arena.
 
---

**COMPETITIVE PERFORMANCE**

  Although Duskatron code is huge, it is **not** suitable for competitive scenarios. It went well against some [bots](https://robowiki.net/wiki/Category:Bots) like ArtOfWar but overall it's pretty weak against sharp shooters or random melee bots.

---

**LICENSE**

You can copy, distribute and take ideas freely but you shall **not** use the same Duskatron's code in competitions against Duskatron due to plagiarism.

---

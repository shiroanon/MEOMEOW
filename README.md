<p align="center">
  <img src="Team_Shiro.png" alt="Team Shiro Banner" width="100%" />
</p>

<h1 align="center">
  <img src="Team_Shiro_Logo.jpg" alt="Team Shiro Logo" width="42" align="absmiddle" />
  Shiro's Submission
</h1>


---

## Overview

Nothing much just let the agent find the best possible team composition and moveset for each Pokémon. 2 meatguards and other hard-hitting Pokémon. simple
---

##  (`team.json`)

| Slot | Pokémon | Cost | Moveset | Primary Role |
|---|---|---|---|---|
| 1 | **Weavile** | 9 | `ice-punch`, `night-slash`, `brick-break`, `x-scissor` | Fastest lead (145 Spe); 4× OHKOs `Garchomp`/`Gliscor`/`Salamence`; checks `Roserade`, `Spiritomb`, `Glaceon`, `Umbreon` |
| 2 | **Garchomp** | 11 | `earthquake`, `dragon-claw`, `stone-edge`, `flamethrower` | Heavy physical/mixed breaker; sweeps `Lucario`, `Toxicroak`, `Togekiss`, `Roserade`, `Metagross`, `Forretress` |
| 3 | **Starmie** | 9 | `surf`, `ice-beam`, `thunderbolt`, `flash-cannon` | Fast special sweeper (135 Spe); `thunderbolt` handles `Milotic`/`Togekiss`; `flash-cannon` hits `Glaceon`/`Weavile` 2× |
| 4 | **Alakazam** | 8 | `psychic`, `focus-blast`, `energy-ball`, `shadow-ball` | 155 SpA / 140 Spe wallbreaker; `energy-ball` 4× OHKOs `Gastrodon`; `shadow-ball` & `focus-blast` cover `Spiritomb`/`Lucario`/`Glaceon` |
| 5 | **Swinub** | 2 | `ice-shard`, `earthquake`, `ice-beam`, `rock-slide` | Priority `ice-shard` revenge-killer for chipped `Garchomp`/`Roserade`/`Togekiss` |
| 6 | **Pichu** | 1 | `volt-tackle`, `iron-tail`, `signal-beam`, `thunderbolt` | 1-point `120` BP `volt-tackle` chip/revenge finisher for `Milotic`/`Togekiss` |

---

##  (`policy.py`)



 **1-Turn Expectimax & Multi-Round 1v1 Exchange Simulator:** Evaluates guaranteed KOs, priority revenge-KOs, high-crit stages (`+1` crit moves), flinch chances, and recoil damage, while gating tactical switches through a multi-round 1v1 simulator (accounting for the free switch-in hit and species-utility weights).
 **Evolution Strategies (ES) Hypertuning:** Hyperparameters (`threat_buffer=1.51`, `stay_thresh=-0.409`, `switch_margin=0.487`, `switch_cd=1`, `ko_bonus=1.505`, `faint_pen=1.518`, `crit_bonus=1.499`, etc.) were tuned across jusy few thousand of simulated battles covering normal, defensive, speed, status, aggressive, patient, canonical, and mild/high-crit boss modes.

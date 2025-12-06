# XL Turbo Gas Turbine vs 16 Large Gas Turbines

A detailed comparison of the XL Turbo Gas Turbine (XLGT) versus running 16 Large Gas Turbines (LGT) in parallel.

## Overview

| Aspect | XLGT | 16 x LGT |
|--------|------|----------|
| **Machine Type** | Large Gas Turbine, XLGT | Gas Turbine, LGT |
| **Speed Multiplier** | 16x (single machine) | 16x total (16 × 1x each) |
| **Equivalent Output** | Same as 16 LGTs | Baseline |

---

## Structure & Space Efficiency

| Aspect | XLGT | 16 x LGT |
|--------|------|----------|
| **Structure Size** | 7×9×7 | 3×3×4 (each) |
| **Total Space** | ~12 LGT footprints | 16 LGT footprints |
| **Controllers** | 1 | 16 |
| **Turbine Rotors** | 12 rotor assemblies | 16 individual rotors |
| **Rotor Requirement** | All 12 must match (same material & size) | Independent |
| **Casing Type** | Reinforced Gas Turbine Casing | Stainless Steel Turbine Casing |

**Winner: XLGT** - 25% more compact, single controller management

---

## Fuel Consumption & Overflow Mechanics

### Maximum Flow Rates

| Turbine | Max Flow | Formula |
|---------|----------|---------|
| **XLGT** | 125% of optimal | Fixed cap |
| **LGT** | 150% / 300% / 450% | Based on overflow multiplier (1/2/3) |

### Overflow Efficiency Formulas

**XLGT** (simple linear penalty):
```
efficiency = 1.0 - |totalFlow - optimalFlow| / optimalFlow
```

**LGT** (complex overflow handling):
```
If totalFlow > optimalFlow:
  efficiency = 1.0 - |totalFlow - optimalFlow| / (optimalFlow × ((overflowMultiplier × 3) - 1))
Else:
  efficiency = 1.0 - |totalFlow - optimalFlow| / optimalFlow
```

The overflow multiplier is determined by turbine material quality:
- `overflowMultiplier = 1 + min(2, toolQuality / 3)`

**Winner: LGT** - More flexible overflow allows better efficiency at higher flow rates

---

## Pollution Output

| Turbine | Pollution Rate | Total for Equivalent Power |
|---------|---------------|---------------------------|
| **XLGT** | 4,000/s | 4,000/s |
| **16 × LGT** | 300/s each | 4,800/s |

**Winner: XLGT** - 16.7% less pollution

---

## Turbine Durability & Damage

### Damage Per Cycle

| Turbine | Damage Behavior | Code Reference |
|---------|-----------------|----------------|
| **XLGT** | 25% chance of 0 damage, otherwise 1 | `(RANDOM.nextInt(4) == 0) ? 0 : 1` |
| **LGT** | Always 1 damage | Fixed |

### Durability Loss Rate

The XLGT processes turbine damage with a `/5` scaling factor to compensate for processing 12 rotors:
```java
aHatch.damageTurbine(lEUt / 5, damageFactorLow, damageFactorHigh);
```

Combined with the 25% damage skip chance, XLGT rotors last slightly longer per EU generated.

**Winner: XLGT** - ~6.25% effective durability savings from damage skip

---

## Fuel Restrictions

| Turbine | Blacklisted Fuels |
|---------|-------------------|
| **XLGT** | Benzene |
| **LGT** | None |

**Winner: LGT** - Can use all gas turbine fuels

---

## Power Output Handling

| Aspect | XLGT | LGT |
|--------|------|-----|
| **Output Data Type** | `long` | `int` |
| **Output Cap** | No explicit cap | Capped at dynamo maximum |
| **Max Amperage** | 16A | Varies by dynamo |

The XLGT's `long` return type prevents integer overflow issues at very high EU/t values.

**Winner: XLGT** - Better support for extreme power levels

---

## Code References

### XLGT Implementation
- **Main Class**: `gtPlusPlus/xmod/gregtech/common/tileentities/machines/multi/production/turbines/MTELargeTurbineGas.java`
- **Base Class**: `gtPlusPlus/xmod/gregtech/common/tileentities/machines/multi/production/turbines/MTELargerTurbineBase.java`

### LGT Implementation
- **Main Class**: `gregtech/common/tileentities/machines/multi/MTELargeTurbineGas.java`
- **Base Class**: `gregtech/common/tileentities/machines/multi/MTELargeTurbine.java`

### Shared Calculator
- **Turbine Stats**: `gregtech/api/util/TurbineStatCalculator.java`

---

## Summary Table

| Category | Winner | Advantage |
|----------|--------|-----------|
| **Space Efficiency** | XLGT | 25% smaller footprint |
| **Management** | XLGT | 1 controller vs 16 |
| **Pollution** | XLGT | 16.7% less pollution |
| **Turbine Durability** | XLGT | 25% damage skip chance |
| **High Power Handling** | XLGT | `long` type prevents overflow |
| **Overflow Flexibility** | LGT | Up to 450% vs 125% max flow |
| **Fuel Options** | LGT | Can use Benzene |
| **Rotor Flexibility** | LGT | Independent rotors |

---

## Recommendations

### Use XLGT When:
- You want compact builds
- You're running at or near optimal flow
- Pollution is a concern
- You need very high EU/t output
- You prefer simpler automation (1 controller)

### Use 16 LGTs When:
- You need overflow flexibility (fuel supply varies)
- You want to use Benzene as fuel
- You prefer independent rotor management
- You have abundant space

---

## Efficiency Formulas Reference

### Base Efficiency (Both Turbines)
```java
baseEfficiency = 0.5 + (0.5 + turbine.getToolCombatDamage()) * 0.1
```

### Gas Efficiency
```java
gasEfficiency = baseEfficiency  // Same as base
```

### Loose Fit Efficiency
```java
looseEfficiency = -0.2 + round(baseEfficiency * 85) * 0.01
looseGasEfficiency = looseEfficiency * 0.95
```

### Optimal Gas Flow
```java
optimalFlow = speedMultiplier * toolSpeed * 50
optimalGasFlow = optimalFlow * material.gasMultiplier
```

### Loose Fit Optimal Flow
```java
optimalLooseGasFlow = 2.0 * optimalGasFlow * pow(1.05, (baseEfficiency - 0.8) * 20)
```

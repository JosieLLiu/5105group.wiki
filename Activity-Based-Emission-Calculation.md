# Method 1: Direct Emission Factor Calculation Method

## Overview

This method estimates greenhouse gas (GHG) emissions by **directly multiplying resource usage by emission factors**. Emission factors represent the CO₂-equivalent emissions per unit of resource consumption, covering various resource types such as water, electricity, gas, and waste.

### Key Features
1. **Simple to Implement**: Calculates emissions by directly multiplying usage by emission factors.
2. **Flexible**: Supports various resource types with customizable emission factors.
3. **Transparent**: Easy-to-follow process suitable for quick deployment.

---

## Code Implementation

### Class: `EmissionCalculator`

The `EmissionCalculator` class encapsulates the core logic for calculating emissions.

#### 1. Initialization

The constructor initializes the **emission factors** for various resource types:

- **Water:** 0.57 kg CO₂e/m³
- **Electricity:** 0.4733 kg CO₂e/kWh
- **Gas:** 0.244 kg CO₂e/kWh
- **Waste:** 0.2–0.4 kg CO₂e/m³ (average used in calculations)

```python
def __init__(self):
    # Define emission factors
    self.emission_factors = {
        'water': 0.57,  # kg CO2e/m³
        'electricity': 0.4733,  # kg CO2e/kWh
        'gas': 0.244,  # kg CO2e/kWh
        'waste': (0.2, 0.4)  # kg CO2e/m³
    }

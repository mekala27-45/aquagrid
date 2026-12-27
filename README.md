# aquagrid

Aquarium life support planner in Python with water chemistry, stocking, equipment risk, and live demo.

## Features

- **Water chemistry:** track pH, ammonia, nitrite, nitrate, temperature, and salinity against target ranges.
- **Stocking:** estimate bioload and flag overstocking or incompatible species before adding livestock.
- **Equipment risk:** score pumps, heaters, filters, and lights by age, redundancy, and failure impact.
- **Live demo:** run the self-contained Python example below to see a sample tank assessment.

## Live demo

```python
tank = {"gallons": 55, "ph": 7.2, "ammonia_ppm": 0.0, "nitrate_ppm": 12, "fish": 18}

def assess(tank):
    chemistry = "stable" if tank["ammonia_ppm"] == 0 and 6.5 <= tank["ph"] <= 7.5 else "check water"
    stocking = "within plan" if tank["fish"] <= tank["gallons"] / 2 else "overstocked"
    return {"chemistry": chemistry, "stocking": stocking, "equipment_risk": "review heater backup"}

print(assess(tank))
# {'chemistry': 'stable', 'stocking': 'within plan', 'equipment_risk': 'review heater backup'}
```

## Roadmap

- Water-change and dosing schedules
- Equipment maintenance reminders
- Stocking compatibility matrix

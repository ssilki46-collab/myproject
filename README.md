# PID Temperature Control of a Stirred Tank Heater

## Problem
Keep the water in a continuously fed tank at 60°C, even when cold water enters.

## Method
Simulated P, PI and PID controllers in Python (NumPy, Pandas, Matplotlib).

## Result
![Result](result.png)

| Controller | Settling time | Final error |
|---|---|---|
| P | Not settled | about 15.5°C |
| PI | 133 s | about 0°C |
| PID | 132 s | about 0°C |

## Conclusion
P control alone does not reach the target. PI and PID reach 60°C and recover after the disturbance. Both perform almost the same for these gains.

## How to run
Open 'pid_tank_heater_final.ipynb' in Google Colab and select Runtime > Run all.

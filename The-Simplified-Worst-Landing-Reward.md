The worst landing reward system is a rule set to compute the rewards basing on th worst landing case.
The worst landing case is the ones that take consume all the fuel to land by moving at the minimum speed.

### Flying reward

During the flight we want the shuttle move toward the platform, so we reward the speed to the platform and we penalize the opposite direction.

The maximum distance movement at a horizontal speed of 3 m/s and vertical speed of 6 m/s is sqrt(3^2 + 6^2) * 025 ~= 1.68 m
Let the reward toward the platform be -1 units/step and the opposite be -9 units/step.

The maximum horizontal movement is 3 * 0.25 = 0.75 m for a reward of _**-3.22 units**_ toward the platform and _**-6.79 units**_ beckward the platform.
The maximum vertical movement is 6 * 0.25 = 1.5 m for a reward of _**-1.43 units**_ descending and _**-8.57 units**_ ascending.

The rewards are
| ds      | Rewards |
|---------|---------|
| -1.68 m | -1      |
| -1.5 m  | -1.43   |
| -0.75 m | -3.22   |
| 0.75 m  | -6.79   |
| 1.5 m   | -8.57   |
| 1.68 m  | -9      |

So the direction parameter is (-9 - -9) / (1.68 - -1.68) ~= _**-2.38**_ and the base parameter is -1 - (-1.68) * -2-38 ~= _**-5**_

At initial position over the platform at the minimum height of 80m, the shuttle should just descend as fast as possible to the platform.
At a vertical speed of 6 m/s the time taken to descend is 80 * 4 / 6 = 53 steps, the sum of rewards is then 53 * (-1.43) ~= _**-75.8 units**_.

The farhest position with direct descend is at 53 * 3 * 0.25 ~= 39.8 m from the platform.
The sum of rewards is than 53 * (-1) ~= _**-53 units**_.

At initial height of 100m the fastest way to descend takes 100 / 6 * 4 = _**66 steps**_.
The farhest position with direct descend is at 66 * 3 * 0.25 ~= 49.5 m from the platform.
The sum of rewards is than 66 * (-1) ~= _**-66 units**_.

The farthest initial positions are at one of the four corners at initial area at 100 * 1.41 = 141m from platform at hight of 100m.
From then the shuttle should move toward the platform at maximum horizontal speed of 3 m/s, therefore it takes 141 * 4 / 3 = 188 steps, the descend movement is 100 / 188 = 0.532 m, the ds is sqrt(0.538^2 + (3 * 0.25)^2) ~= 0.921 m and the reward is -0.921 * (-2.38) - 5 ~= -2.81 units.
The sum of rewards is than 188 * (-2.81) ~= _**-528 units**_.

The range of rewards for best paths is between -53 units and -528 units with difference of 475 units.
 
We can estimate the necessary fuel to land from any initial position by adding a contingency of 30% to the fuel necessary to land from the farthest location, that is 188 * 1.3 = _**244 units**_.

The total return for flying cases are
| Distance from platform | Height | Return     |
|------------------------|--------|------------|
| 0 m                    | 80 m   | -77 units  |
| 39.8 m                 | 80 m   | -53 units  |
| 49.5 m                 | 100 m  | -66 units  |
| 141 m                  | 100 m  | -528 units |

To consume all the fuel the shuttle have to fly for 244 time units.
If it starts at 141 m from the platform at 100 m of hight the ds is sqrt(141^2+100^2) / 244 ~= 0.708 m, the reward is -3.31 units and the rewards sum is -3.31 * 244 = _**-808 units**_

If it starts at 100 m of hight over the platform the ds is 100 / 244 ~= 0.41 m, the reward is -4.02 units and the rewards sum is -4.02 * 244 = _**-981 units**_

The total returns for flying cases at worst landing case are
| Distance from platform | Return     |
|------------------------|------------|
| 0 m                    | -808 units |
| 141 m                  | -981 units |

The parameter vector is
```yaml
    flying:
      base: -5
      direction: -2.38
```

### Landed reward

In case of landed on the platform we set the a reward equal to the negate of average of best path flying rewards, that's -(-53 + (-528) ) / 2 ~= _**291 units**_, so that the average reward should tend to 0.

The minimum return is -528 + 291 = -237 unitsand the maximum is -53 + 291 = 238 units. The range is between -237 and 238 units.

The return for land cases are
| Distance from platform | Height | Return     |
|------------------------|--------|------------|
| 0 m                    | 80 m   | 214 units  |
| 39.8 m                 | 80 m   | 238 units  |
| 49.5 m                 | 100 m  | 225 units  |
| 141 m                  | 100 m  | -237 units |

The return for land cases at worst landing case are
| Distance from platform | Return     |
|------------------------|------------|
| 0 m                    | -517 units |
| 141 m                  | -690 units |

The parameter vector is
```yaml
    landed:
      base: 291
```

### Crashing on platform reward

In case of crashing on platform we set the reward of _**-1 unit**_.

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      base: -1
    vCrashedOnPlatform:
      base: -1
```

### Landing out of platform reward

In case of landing out of platform we penalize the distance from the platform.

To discourage the choice of states that lead to landing out of the platform we must penalize with respect to the minimum worst landing case (-690 units) which still remains a better choice. The reward base has to be less than -690, let'it be _**-700 units**_.

We need also to penalize the distance from platform, the penalty shouhld be stronger than the ones generated by flying to adjacent zones at worst landing case.

The general function to compute rewards is
```
dr = [m dS . R / |R| + q dt] / Dt = [m  V.R / |R| + q] / Dt dt
```
where `Dt` is a time scale due to the constant interval sampling of 0.25 s.

Let's compute the total rewards flyng for a distance D to platformt for a time T
In such case `dS . R / |R| = dx` and `V.R / |R| = vx` so 
```
R = Int (m vx + q) / Dt dt = Int (m D / T + q) / Dt dt = (m D + Q T) / Dt
```

The distance penality have to be less than m / Dt ~= -9.52, let it be _**-10 units/m**_.

The rewards for landing out of platform is (D - 10) * (-10) - 700 = _**-10 * D - 600**_

Starting from the farthest initial location at 141m at height of 100 m from the platform and descending to the maximum speed, the shuttle land at 141 - 49.5 ~= 92m from the platform where we expect to have a reward of _**-1520 units**_.

The worst case is when the shuttle uses all the fuel flying opposite the platform.
The final distance is 244 * 3 * 0.25 + 141 ~= 324m and the reward is _**-3840 units**_.

The rewards due to the platform distance are
| Distance from platform | Reward      |
|------------------------|-------------|
| 10m                    | -700  units |
| 92m                    | -1520 units |
| 324m                   | -3840 units |

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -600
      distance: -10
```

### Crashing out of platform reward

In case of crash out of platform we penalize the same of landing out of platform and reducing by 1 unit the base rewards.

The rewards due to the crashing out of platform are
| Distance from platform | Reward      |
|------------------------|-------------|
| 10m                    | -700  units |
| 92m                    | -1520 units |
| 324m                   | -3840 units |

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -600
      distance: -10
```

### Out of fuel reward

In case of out of fuel we penalize both the distance from the platform and the height from ground.

We impose the distance factor from platform is the same of landing out of platform and the height factor bethe ones due to flying vertical (2 m/s) at a speed less then minimum vertical speed (3 m/s), -0.1 * dh / vz / dt = -0.1 / 2 / 0.25 dh ~= -0.2 dh

The reward just over the platform is _**-27.4 units**_ , at 100m from the platform is at an height of 150m is _**-28.4 units**_

The rewards are
|Height | 0m from platform | 100m from platform |
|-------|------------------|--------------------|
| 0 m   | -27.4 units      | -67.4 units        |
| 150m  | -57.4 units      | -97.4 units        |

The parameter vector will be
```yaml
    outOfFuel:
      base: -27.4
      distance: -0.4
      height: -0.2
```

### Out of range reward

The out of range case happens flying up to the max height that is 150m or vertically to the nearest boundary edge at 500m from the platform.

At horizontal speed of 3 m/s and starting from the farthest location from the platform 100m the shuttle takes (500 - 100) * 4 / 3 ~= 533 steps therefore unattainable due to insufficient fuel.
The only way to reach the out of range is by flying too high. In this case we want penalize the distance from the platform with the same factor of landing out of platform.

Starting at 100m over the platform ascending to 150m at 6 m/s it takes 50 / 6 * 4 = 33 steps.
Starting at 150 m over the platform and descrendind at the remaining fuel availability 244 - 33 ~= 211 units, the shuttle moves at 0.711 m/step with a rewards of -6.69 units/step and a total return of -6.69 * 211 + 291 ~= -1121 units.
The base reward for out of platform must be less then -1121, let it be _**-1150 units**_
The reward is -10 * D - 1150

Starting from the farthest location at 141m from the platform and altitude of 80m, flying toward the platform at horizontal speed of 3 m/s the shuttle leaves the area at 141 - 3 * 47 / 4 ~= 106m from platform with a rewards of _**-2210 units**_.

The rewards are
| Distance | Rewards     |
|----------|-------------|
| 0m       | -1150 units |
| 106m     | -2210 units |

The parameter vector will be
```yaml
    outOfRange:
      base: -1150
      distance: -10
```

### Reward range

The reward range for not exterme cases is between _**1 and -92 units**_
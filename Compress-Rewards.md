The compress reward system is a rule set to compute the rewards that apply the same principle of the [prioritized rewards](Prioritized-Rewards) but limits the range of rewards.

The prioritized rewards system considers the final return to assign the rewards bringing to a high range of rewards.
The result is that the final status with high priority, such as Landed, has absolute rewards values that is smaller than the low priority states. This reduces the agent's sensitivity to small changes in rewards.

To resolve this issue we consider to priority the rewards instead of returns.

The prioritization is obtained by assigning to each ordered state a corresponded ordered maximum level of rewards.

So let the maximum level of rewards be in the range between -1 and 1.

| States                                       | Priority | Max rewards |
|----------------------------------------------|----------|-------------|
| Landed                                       | Higher   | 1           |
| HCrashedOnPlatform, VCrashedOnPlatform       | ...      | -0.2        |
| LandedOutOfPlatform                          | ...      | -0.4        |
| VCrashedOutOfPlatform, HCrashedOutOfPlatform | ...      | -0.6        |
| OutOfFuel                                    | ...      | -0.8        |
| OutOfRange                                   | Lowest   | -1          |

### Flying reward

During the flight we want the shuttle move toward the platform, so we reward the direction to the platform and we penalize the opposite direction.

Let the reward toward the platform be -0.1 units/step and the opposite be -1 units/step.
We compute the sum of the rewards assuming the shuttle follows the direct path to the platform.
The best initial position is over the platform at the minimum height of 80m.
The shuttle should just descend as fast as possible to the platform.
At a vertical speed of 6 m/s the time taken to descend is 80 * 4 / 6 = 53 steps.
The sum of rewards is than 53 * (-0.1) ~= _**-5 units**_.

The farthest initial positions are at one of the four corners at initial area at 100 * 1.41 = 141m from platform.
From then the shuttle should move toward the platform at maximum horizontal speed of 3 m/s, therefore it takes 141 * 4 / 3 = 188 steps.
The sum of rewards is than 188 * (-0.1) ~= _**-19 units**_.
 
We can estimate the necessary fuel to land from any initial position by adding a contingency of 30% to the fuel necessary to land from the farthest location, that is 188 * 1.3 = 244 units.

The worst flying case is when the shuttle uses all the available fuel for example flying in a circular path directing to a orthogonal direction to the platform at a rewards of -0.55 units/step. The final return is -19 + (244-188) * (-0.55) ~= _**-50 units**_.

The rewards are
| rho | Rewards |
|-----|---------|
| -1  | -1      |
| 1   | -0.1    |

So the direction parameter is (-0.1 - -1) / (1 - -1) ~= 0.45 and the base parameter is -1 - (-1) * 0.45 ~= -0.55

The parameter vector is
```yaml
    flying:
      base: -0.55
      direction: 0.45
```

### Landed reward

In case of landed on the platform we set the reward to _**+1 unit**_.

The final results are _**-18 unites**_ in case of farthest initial location, _**-4 units**_ in case of nearest initial location and _**-49 units**_ in the worst case when the shuttle uses all the fuel.

| Cases                     | Return |
|---------------------------|--------|
| Nearest initial location  | -4     |
| Farthest initial location | -18    |
| Worst case                | -49    |

The parameter vector is
```yaml
    landed:
      base: 1
```

### Crashing on platform reward

In case of crashing on platform we penalize the exceeding speed.

We want the difference of rewards due to the exceeding speed be of 1 unit

The rewards are
| Horizontal exceeding speed | Vertical exceeding speed | Reward |
|----------------------------|--------------------------|--------|
| 0 m/s                      | 0 m/s                    | -0.2  |
| 2 m/s                      | 4 m/s                    | -1.2  |

We always consider the paths that bring to the platform. The best case is -5 units of flying return so the final return will be (-5 - 0.2) ~= _**-5 units**_.

In case of farthest initial position and no exceeding speed we will have a return of -19 - 0.2 ~= _**-19.2 units**_.
In case of maximum exceeding speed we have a return of -5 - 1.2 ~= _**-6 units**_ for the nearest initial position, -19 - 1.2 ~= _**-20 units**_ and -50 - 1.2 ~= _**-51 units**_ in the worst case.

| Case                      | Exceeding speed | Return    |
|---------------------------|-----------------|-----------|
| Nearest initial location  | 0 m/s           | -5 units  |
| Nearest initial location  | Max             | -6 units  |
| Farthest initial location | 0 m/s           | -19 units |
| Farthest initial location | Max             | -20 units |
| Worst case                | Max             | -51 units |

The horizontal factor parameter is -1 / 2 ~= -0.5, the vertical factor parameter is -1 / 4  ~= -0.25

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      base: -0.2
      hspeed: -0.5
      vspeed: -0.25
    vCrashedOnPlatform:
      base: -0.17
      hspeed: -0.5
      vspeed: -0.25
```

### Landing out of platform reward

In case of landing out of platform we penalize the distance from the platform.

The best landing location is just out the platform at 10m, the reward is -0.4 units.
Starting from the farthest initial location at 141m from the platform and descending to the maximum vertical speed of 6 m/s, the shuttle land at 141 . 53 * 3 / 4 ~= 101m from the platform.
We want the difference of rewards due to the distance be of 1 unit so that the rewards at 100m is -1.4 units.

Let us compute the flying return for the fastest case that is a descend to fastest vertical speed to land just at 10 m from the platform, just out of the platform.
As seen in the landing the descent takes 53 steps for a return of about -5 units.
The return is -5 - 0.4 ~= _**-5 units**_.

In case of starting from the farthest initial location and descending directly the return is -18 - 1.4 ~= _**-19 units**_.
In case of starting from the farthest initial location and descending planning to 10m from the platform it takes (141 - 10) * (-0.1) - 0.4 ~= _**-13 units**_.

The worst case is when the shuttle uses all the fuel flying opposite the platform.
The distance factor is -1 / (100 - 10) ~= -0.0111 and the base factor is -0.4 - 10 * (-0.0111) ~= -0.29
The final distance is 244 * 3 / 4 + 141 ~= 324m, the reward is 324 * (-0.0111) - 0.29 ~= _**-3.9 units**_ and a final return of -3.9 + 244 *(-1) ~= _**-248 units**_.

The rewards due to the platform distance are
| Distance from platform | Reward       |
|------------------------|--------------|
| 10m                    |  -0.4 units |
| 100m                   |  -1.4 units |
| 324m                   |  -3.9 units  |

The returns are
| Case                                  | Distance from platform | Return     |
|---------------------------------------|------------------------|------------|
| Nearest initial location              | 10m                    | -5 units   |
| Farthest initial location by planning | 10m                    | -13 units  |
| Farthest initial location             | 100m                   | -18 units  |
| Worst case                            | 324m                   | -248 units |

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -0.219
      distance: -0.0111
```

### Crashing out of platform reward

In case of crash out of platform we penalize both the distance from the platform and the exceeding speed.
We assume the penalty factor due to the distance be comparable to the penalty factor due to the exceeding speed.
We apply the same reasoning and results of the previous case of landing out of platform and add just the exceeding speed factor.

The rewards are
| Horizontal exceeding speed | Vertical exceeding speed | 10m from platform | 100m from platform |
|----------------------------|--------------------------|-------------------|--------------------|
| 0 m/s                      | 0 m/s                    | -0.6 units        | -1.6 units         |
| 2 m/s                      | 4 m/s                    | -1.6 units        | -2.6 units         |

The case at the nearest position from platform and no exceeding speed has a return of -5 - -0.6 ~= _**-6 units**_.
The case at the nearest position from platform and maximum exceeding speed has a return of -5 - -1.6 ~= _**-7 units**_.
The case at the farther position planning to 10m from platform at no exceeding speed has a return of (141 - 10) * (-0.1) - 0.6 ~= _**-14 units**_.
The case at the farther position planning to 10m from platform and maximum exceeding speed has a return of (141 - 10) * (-0.1) - 1.6 ~= _**-15 units**_.
The case at the farther position do direct land at 100m from platform at no exceeding speed has a return of -5 - 1.6 ~= _**-7 units**_.
The case at the farther position do direct land at 100m from platform at maximum exceeding speed has a return of -5 - 2.6 ~= _**-8 units**_.

The distance factor is -1 / (100 - 10) ~= -0.0111 and the base factor is -0.6 - 10 * (-0.0111) ~= -0.49
The horizontal exceeding speed is -1 / 2 ~= -0.5 units and the vertical exceeding speed is -1 / 4 ~= -0.25 units.

The worst case happens when the impact position is at maximum distance of 324m and the maximum exceeding speed, the reward is 324 * (-0.0111) - 0.49 - 1 ~= _**-5.1 units**_ and a final return of -5.1 + 244 *(-1) ~= _**-249 units**_.

The returns are
| Case                      | Exceeding speed | Return    |
|---------------------------|-----------------|-----------|
| Nearest position to 10m   | 0 m/s           | -6 units  |
| Nearest position to 10m   | Max             | -7 units  |
| Farther position to 100 m | 0 m/s           | -7 units  |
| Farther position to 100 m | Max             | -8 units  |
| Farther position to 10 m  | 0 m/s           | -14 units |
| Farther position to 10 m  | Max             | -15 units |
| Worst case                | Max             | -249 units |

The parameter vector will be
```yaml
    hCrashedOutOfPlatform:
      base: -0.49
      distance: -0.0111
      hspeed: -0.5
      vspeed: -0.25
    vCrashedOutOfPlatform:
      base: -0.49
      distance: -0.0111
      hspeed: -0.5
      vspeed: -0.25
```

### Out of fuel reward

In case of out of fuel we penalize both the distance from the platform and the height from ground.

We need the maximum reward, at 0m from the platform and 0m of height, be -0.8 units
Than we impose that the difference of reward due to the distance be equal to the penalty factor due to the height.

The rewards are
|Height | 0m from platform  | 100m from platform |
|-------|-------------------|--------------------|
| 0 m   | -0.8 units         | -1.8 units          |
| 150m  | -1.8 units         | -2.8 units          |

The best case is to fly as long as possible to arrive to the platform at height tending to 0m.
In such case the sum of rewards of flying steps is 244 * (-0.1) ~= -24 units.
Under this condition return is -24 - 0.8 ~= -25 units

The returns will be

|Height | 0m from platform  | 100m from platform |
|-------|-------------------|--------------------|
| 0 m   | -25 units         | -26 units          |
| 150m  | -27 units         | -27 units          |

The distance factor is -1 / 100 ~= -0.1, the height factor is -1 / 150 ~= -0.00667 and the base factor is 0.8

The worst case is when the shuttle flies from the farthest location ascending to the highest height.
The final reward is 324 * (-0.1) - 1 - 0.8 ~= -34 units.
The return is 244 * (-1) - 34 ~= _**-66 units**_.

The returns are
| Case                      | Distance | Height | Return    |
|---------------------------|----------|--------|-----------|
| Best                      | 0m       | 0m     | -24 units |
| Best                      | 100m     | 0m     | -25 units |
| Best                      | 0m       | 150m   | -25 units |
| Best                      | 0m       | 150m   | -26 units |
| Worst                     | 324m     | 150m   | -66 units |

The parameter vector will be
```yaml
    outOfFuel:
      base: -0.8
      distance: -0.1
      height: -6.67e-3
```

### Out of range reward

The out of range case happens flying up to the max height that is 150m or vertically to the nearest boundary edge at 500m from the platform.

At horizontal speed of 3 m/s and starting from the farthest location from the platform 100m the shuttle takes (500 - 100) * 4 / 3 ~= 533 steps therefore unattainable due to insufficient fuel.
The only way to reach the out of range is by flying too high.
In this case we want penalize the distance from the platform.

Starting from the farthest location at 141m from the platform and altitude of 80m, flying toward the platform at horizontal speed of 3 m/s the shuttle leaves the area at 141 - 3 * 47 / 4 ~= 106m from platform

The rewards are
| Distance | Rewards  |
|----------|----------|
| 0m       | -1 units |
| 106m     | -2 units |

Flying upward at vertical speed of 6 m/s from the highest location of 100m the shuttle takes (150 - 100) * 4 / 6 ~= 33 steps.
The flying return is 33 * (-0.1) ~= -3 units. In this case the return when leaving above the platform is -3 - 1 ~= _**-4 units**_.

If the shuttle starts at the lowest height of 80m it takes (150 - 80) * 4 / 6 ~= 47 steps and the flying return is 47 * (-0.1) ~= -5 steps
Again the return when leaving above the platform is -5 - 1 ~= -**-6 units**_.

Starting from the farthest location at 141m from the platform and altitude of 80m, flying toward the platform the return is -5 - 2 ~= -**-7 units**_.

The distance factor is -1 / 106 ~= -0.0943 and the base factor is -1.

The worst case is when the shuttle exit at farthest location using all the available fuel starting from the farthest location at 141m.
It flies to 141 + 244 * 3 / 4 ~= 324m from the platform.
The rewards is 324 * (0.0943) - 1 ~= -32 units and the return is 244 * (-1) -32 ~= _**-275 units**_

The returns are
| Case                                       | Rewards    |
|--------------------------------------------|------------|
| Highest location of 100m over the platform | -4 units   |
| Lowest location of 80m over the platform   | -5 units   |
| Worst case                                 | -275 units |

The parameter vector will be
```yaml
    outOfRange:
      base: -1
      distance: -0.0943
```

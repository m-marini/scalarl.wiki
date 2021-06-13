The worst landing reward system is a rule set to compute the rewards that apply the same principle of the [prioritized rewards](Prioritized-Rewards) but basing on th worst landing case.
The worst landing case is the ones that take consume all the fuel to land by moving at the minimum speed.

Let's start with the positive reward to 1 units in case of landed.
The worst cases are sorted by priority with a differential rewards of 1 unit.

| States                                       | Differential base rewards |
|----------------------------------------------|---------------------------|
| HCrashedOnPlatform, VCrashedOnPlatform       | -1                        |
| LandedOutOfPlatform                          | -2                        |
| VCrashedOutOfPlatform, HCrashedOutOfPlatform | -3                        |
| OutOfFuel                                    | -4                        |
| OutOfRange                                   | -5                        |

### Flying reward

During the flight we want the shuttle move toward the platform, so we reward the direction to the platform and we penalize the opposite direction.

Let the reward toward the platform be -0.06 units/step and the opposite be -0.1 units/step.
We compute the sum of the rewards assuming the shuttle follows the direct path to the platform.
The best initial position is over the platform at the minimum height of 80m.
The shuttle should just descend as fast as possible to the platform.
At a vertical speed of 6 m/s the time taken to descend is 80 * 4 / 6 = 53 steps.
The sum of rewards is than 53 * (-0.06) ~= _**-3 units**_.

The farthest initial positions are at one of the four corners at initial area at 100 * 1.41 = 141m from platform.
From then the shuttle should move toward the platform at maximum horizontal speed of 3 m/s, therefore it takes 141 * 4 / 3 = 188 steps.
The sum of rewards is than 188 * (-0.06) ~= _**-11 units**_.
 
We can estimate the necessary fuel to land from any initial position by adding a contingency of 30% to the fuel necessary to land from the farthest location, that is 188 * 1.3 = 244 units.

The worst flying case is when the shuttle uses all the available fuel for example flying in a circular path directing to a orthogonal direction to the platform at a rewards of -0.08 units/step. The final return is -11 + (244-188) * (-0.08) ~= _**-15.5 units**_.

The rewards are
| rho | Rewards |
|-----|---------|
| -1  | -0.1    |
| 1   | -0.06   |

So the direction parameter is (-0.06 - -0.1) / (1 - -1) ~= 0.02 and the base parameter is -0.1 - (-1) * 0.02 ~= -0.08

The parameter vector is
```yaml
    flying:
      base: -0.08
      direction: 0.02
```

### Landed reward

In case of landed on the platform we set the reward to _**+1 unit**_.

The worst landing case at any point is the one that consume all the fuel to land, that is -0.1 * 244 + 1 ~= _**-23.4 units**_

The parameter vector is
```yaml
    landed:
      base: 1
```

### Crashing on platform reward

In case of crashing on platform we penalize the exceeding speed.

To discourage the choice of states that lead to Crashing on the platform we must penalize with respect to the worst landing case which still remains a better choice. So the reward is the -23.4 - 1 ~=  _**-24.4 units**_

We want the difference of rewards due to the exceeding speed be of 1 unit equaly weighted.
The horizontal factor is -0.5 / 2 ~= _**-0.25 s/m**_ and the vertical factor is 0.5 / 4 ~= _**-0.125 s/m**_

The rewards are
| Horizontal exceeding speed | Vertical exceeding speed | Reward |
|----------------------------|--------------------------|--------|
| 0 m/s                      | 0 m/s                    | -24.4  |
| 2 m/s                      | 4 m/s                    | -25.4  |

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      base: -24.4
      hspeed: -0.25
      vspeed: -0.125
    vCrashedOnPlatform:
      base: -24.4
      hspeed: -0.25
      vspeed: -0.125
```

### Landing out of platform reward

In case of landing out of platform we penalize the distance from the platform.

To discourage the choice of states that lead to landing out of the platform we must penalize with respect to the worst landing case which still remains a better choice.
So the reward is the -23.4 - 2 ~=  _**-25.4 units**_.

Starting from the farthest initial location at 141m from the platform and descending to the maximum vertical speed of 6 m/s, the shuttle land at 141 . 53 * 3 / 4 ~= 101m from the platform where we expect to have -1 extrarewards due to distance.
The reward is - (d - 10) / (101 - 10) - 25.4, -0.011 * d - 25.3

The worst case is when the shuttle uses all the fuel flying opposite the platform.
The final distance is 244 * -0.133 + 141 ~= 324m, the reward is _**-42.2**_.

The rewards due to the platform distance are

| Distance from platform | Reward      |
|------------------------|-------------|
| 10m                    | -25.4 units |
| 101m                   | -26.4 units |
| 324m                   | -28.9 units |

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -25.3
      distance: -0.011
```

### Crashing out of platform reward

In case of crash out of platform we penalize both the distance from the platform and the exceeding speed.
Lets the factor of distance and exceedind speeds bw equaly distributed and the maximum rewards be -23.4 - 3 ~= _**-26.4 units**_.

The distance factor is -0.333 * (d - 10) / (101 - 10) - 26.4 ~=  -0.00366 * d - 26.4
The horizontal exceeding speed factor is -0.333 / 2 ~= _**-0.167 s/m**_ and the verticale exeeeding speed factor is -0.333 / 4 ~= _**-0.0833 s/m**_

The rewards are
| Horizontal exceeding speed | Vertical exceeding speed | 10m from platform | 100m from platform |
|----------------------------|--------------------------|-------------------|--------------------|
| 0 m/s                      | 0 m/s                    | -26.4 units       | -26.8 units        |
| 2 m/s                      | 4 m/s                    | -27.1 units       | -27.4 units        |

The parameter vector will be
```yaml
    hCrashedOutOfPlatform:
      base: -26.4
      distance: -0.00366
      hspeed: -0.167
      vspeed: -0.0833
    vCrashedOutOfPlatform:
      base: -26.4
      distance: -0.00366
      hspeed: -0.167
      vspeed: -0.0833
```

### Out of fuel reward

In case of out of fuel we penalize both the distance from the platform and the height from ground.

We impose the distance factor from platform and the height from ground be equaly distributed

The reward just over the platform is _**-27.4 units**_ and the reqward at 100m from the platform at an hoight og 150m is _**-28.4 units**_

The rewards are
|Height | 0m from platform | 100m from platform |
|-------|------------------|--------------------|
| 0 m   | -27.4 units      | -27.9 units        |
| 150m  | -27.9 units      | -28.4 units        |

The parameter vector will be
```yaml
    outOfFuel:
      base: -27.4
      distance: -0.005
      height: -0.00333
```

### Out of range reward

The out of range case happens flying up to the max height that is 150m or vertically to the nearest boundary edge at 500m from the platform.

At horizontal speed of 3 m/s and starting from the farthest location from the platform 100m the shuttle takes (500 - 100) * 4 / 3 ~= 533 steps therefore unattainable due to insufficient fuel.
The only way to reach the out of range is by flying too high. In this case we want penalize the distance from the platform.

Starting from the farthest location at 141m from the platform and altitude of 80m, flying toward the platform at horizontal speed of 3 m/s the shuttle leaves the area at 141 - 3 * 47 / 4 ~= 106m from platform

The reward over the platform at a height of 150 m is _**-28.4 units**_ and at 106m of distance is _**-29.4 units**_.

The rewards are
| Distance | Rewards     |
|----------|-------------|
| 0m       | -28.4 units |
| 106m     | -29.4 units |

The parameter vector will be
```yaml
    outOfRange:
      base: -28.4
      distance: -0.00943
```

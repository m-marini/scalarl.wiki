The worste landing reward system is a rule set to compute the rewards that apply the same principle of the [prioritized rewards](Prioritized-Rewards) but basing on th worste landing case.
The worste landing case is the ones that take consume all the fuel to land by moving at the minimum speed.

Let's start with the positive reward to 1 units in case of landed.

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

The worst landing case at any point is the one that consume all the fuel to land, that is -0.1 * 244 ~= _**-24.4 units**_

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

The horizontal factor parameter is -1 / 2 ~= -0.5, the vertical factor parameter is -1 / 4  ~= -0.25

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      base: -0.2
      hspeed: -0.5
      vspeed: -0.25
    vCrashedOnPlatform:
      base: -0.2
      hspeed: -0.5
      vspeed: -0.25
```

### Landing out of platform reward

The reward has to be less than the worst landing case that is the ones consuming all the fuel available flying to the platform at minimum speed minus the priority reward.
That is -0.1 * 244 + 1 -0.4 ~= -23.8 units

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -23.8
```

### Crashing out of platform reward

The reward has to be less than the worst landing case that is the ones consuming all the fuel available flying to the platform at minimum speed minus the priority reward.
That is -0.1 * 244 + 1 -0.6 ~= -24 units

The parameter vector will be
```yaml
    hCrashedOutOfPlatform:
      base: -24
    vCrashedOutOfPlatform:
      base: -24
```

### Out of fuel reward

The reward has to be less than the worst landing case that is the ones consuming all the fuel available flying to the platform at minimum speed minus the priority reward.
That is -0.1 * 244 + 1 -0.8 ~= -24.2 units

The parameter vector will be
```yaml
    outOfFuel:
      base: --24.2
```

### Out of range reward

The out of range case happens flying up to the max height that is 150m or vertically to the nearest boundary edge at 500m from the platform.

The reward has to be less than the worst landing case that is the ones consuming all the fuel available flying to the platform at minimum speed minus the priority reward.
That is -0.1 * 244 + 1 -1 ~= -24.4 units

The parameter vector will be
```yaml
    outOfRange:
      base: -24.4
```

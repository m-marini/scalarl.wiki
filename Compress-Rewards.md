
A reward system framework is necessary to better address the long term reward problem.

The reward should consider the distance from the platform and the speed of shuttle.
In particolar the reward should penalize

- the horizontal distance from the platform (0, 0, 0)
- the height
- speed directions opposite the platform direction
- horizontal speeds exceeding the optimal horizontal speed 
- vertical speeds exceeding the optimal vertical speed

The speed direction reward is proportional to the scalar product of speed versor and platform versor:
```
rho = - (v . r) / (|v| |r|)
```
* `r` is the shuttle position 
* `v` is the shuttle speed

The optimal horizontal speed should be in range between 0 and the  horizontal landing speed. The optimal vertical speed should be in range between but 0 and the vertical landing speed.

The speed surplus may be compute as
```
dv =  max( |v - v0| - dv, 0 
v0 = (vmin + vmax) / 2
dv = (vmax - vmin) / 2
```

For each state _s_ we define the reward as
```
R = fs(r, v)
R = gs(rho, rh, z, dvh, dvz)
rh = sqrt(x^2 + y^2)
vh = sqrt{vx^2 + vy^2)
gs(rho, rh, z, vh, vz) = a(s) + arho(s) rho + arh(s) rh + az(s) z + avh(s) dvh  + avz(s) dvz
```

The reward is composed by:
- `a(s)` a fixed base value positive if the state is desired or negative if the status is undesired
- `arho(s)` a non negative value depending on direction difference,
- `arh(s)` a non positive alue depending on horizontal distance from platform,
- `az(s)` a non positive value depending on height,
- `avh(s)` a non positive value depending on horizontal speed exceeding the optimal horizontal speed
- `avz(s)` a non positive value depending on absolute difference between vertical speed and optimal speed.

### Flying reward

During the flight we want the shuttle move toward the platform, so we reward the direction to the plaftorm and we penalize the opposite direction.

Let the reward toward the platform be -0.1 units/step and the opposite be -1 units/step.
We compute the sum of the rewards assuming the shuttle follows the direct path to the platform.
The best initial position is over the platform at the minimum hight of 80m.
The shuttle should just descend as fast as possible to the platform.
At a vertical speed of 6 m/s the time taken to descend is 80 * 4 / 6 = 53 steps.
The sum of rewards is than 53 * (-0.1) ~= _**-5 units**_.

The farhest initial positions are at one of the four cornersaf initial area at 100 * 1.41 = 141m from platform.
From then the shuttle should move toward the platform at maximum horizontal speed of 3 m/s, therfore it takes 141 * 4 / 3 = 188 steps.
The sum of rewards is than 188 * (-0.1) ~= _**-19 units**_.
 
We can estimate the necessary fuel to land from any initial position by adding a contingency of 30% to the fuel necessary to land from the farhest location, that is 188 * 1.3 = 244 units.

The worst flying case is when the shuttle uses all the available fuel for example flying in a circulary path directing to a orthogonal direction to the platform at a rewards of -0.55 units/step. The final return is -19 + (244-188) * (-0.55) ~= _**-50 units**_.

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

In case of landed on the platform we what the total return be positive.

Let it be at least _**+1 unit**_ in the worst case when the shuttle uses all the fuel.

To have such result we need a final rewards of +51 unit in case of landed in the platform.

The final results are _**+32 unites**_ in case of farhest initial location and _**+46 units**_ in case of nearest initial location.

The parameter vector is
```yaml
    landed:
      base: 51
```

### Bad final states

Let's order the bad final states by severity:

| States                                       | Severity |
|----------------------------------------------|----------|
| HCrashedOnPlatform, VCrashedOnPlatform       | Low      |
| LandedOutOfPlatform                          | ...      |
| VCrashedOutOfPlatform, HCrashedOutOfPlatform | ...      |
| OutOfFuel                                    | ...      |
| OutOfRange                                   | High     |

### Crashing on platform reward

In case of crashing on platform we penalize the exceeding speed and we want the return be negative.

We always consider the paths that bring to the platform. The best case is -5 units of flying return, we can shift it to _**-1 unit**_ by adding a final reward of 4 if the exceeding speed tend to 0 m/s.

In case of farhest initial position and no exceeding speed we will have a return of -19+4 ~= _**-15 units**_.

In the worst cases we have a return of -50+4 ~= _**-46 units**_.

Than we want the difference of rewards due to the exceeding speed be similar to the difference due to the initial condition so that is -14 units.
So in case of maximum exceeding speed we have a return of -1 - 14 ~= _**-15 units**_ for the nearest initial position, -15-14 ~= _**-29 units**_ and -46-14 ~= _**-60 units**_ in the worst case.

The rewards are
| Horizantal exceeding speed | Vertical exceeding speed | Reward |
|----------------------------|--------------------------|--------|
| 0 m/s                      | 0 m/s                    | +4     |
| 2 m/s                      | 4 m/s                    | -10    |

So the horizontal factor parameter is (-10 - 4) / 2 ~= -7, the vertical factor parameter is (-10 - 4) / 4  ~= -3.5 and the base parameter is 4

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      base: 4
      hspeed: -7
    vCrashedOnPlatform:
      base: 4
      vspeed: -3.5
```

### Landing out of platform reward

In case of landing out of platform we penlize the distance from the platform.

Let us compute the flying return for the fastest case that is a descend to fastest vertical speed to land just at 10 m from the platform, just out of the platform.
As seen in the landing the descent takes 53 steps for a return of about -5 units. We wnat the return be always less then the return in case the shuttle crash on the platform at exceeding speed tending to 0 m/s so be less then _**-15 units**_.

The reward at 10m of land should be -10 units.

Starting from the farhest initial location at 141m from the platform and planing to 10m from the platform at a horizontal speed of 3 m/s, the shuttle takes (141 - 10) * 4 / 3 ~= 175 steps equivalent to 175 * (-0.1) ~= -18 units.
In such case the returns is -18-10 ~= _**-28 units**_  and the difference due to the initial position is (18-5) ~= 13 units.

Starting from the farhest initial location at 141m from the platform and descending to the maximum vertical speed of 6 m/s, the shuttle land at 141 . 53 * 3 / 4 = 101m from the platform.
To make the learning process sensible to the platform distance, we ensure the return in this case be less then the return of planning path from the highest height, that is less ~< -15-13 ~< -28 units. Let say it is _**-30 units**_.

The reward due to the platform distance be

| Distance from platform | Reward     |
|------------------------|------------|
| 10m                    |  -10 units |
| 100m                   |  -25 units |

The distance factor is (-25 - -10) / (100 -10) ~= -0.167 and the base factor is -10 - 10 * (-0.167) ~= -8.33

The worst case is when the shuttle uses all the fuel flying opposite the platform.
The final distance is 244 * 3 / 4 + 141 ~= 324m, the rewards is (324 - 10) * (-25+10) / (100 - 10) -10 ~= -62 units and a final return of -62 + 244 *(-1) = _**-306 units**_.

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -8.33
      distance: -0.167
```

### Crashing out of platform reward

In case of crash out of platform we penalize both the distance from the platfrom and the exceeding speed.
We assume the penalty factor due to the distance be comparable to the penalty factor due to the exceeding speed.
We apply the same reasoning and results of the previous case of landing out of platform and add just the exceeding speed factor.

The case when the initial position allows to arrive to 10m from platform and maximum exceeding speed has a return of -15 - 15 ~= _**-30 units**_.

The case when the impact is at 10m from platform and maximum exceeding speed has a return of -30 - 15 ~= _**-45 units**_.

The worst case happens when the impact position is at maximum distance of 324m and the maximum exceeding speed, that is -306 - 15 ~= _**-321 units**_.

The rewards are
| Horizontal exceeding speed | Vertical exceeding speed | 10m from platform | 100m from platform |
|----------------------------|--------------------------|-------------------|--------------------|
| 0 m/s                      | 0 m/s                    | -10 units         | -25 units          |
| 2 m/s                      | 4 m/s                    | -25 units         | -40 units          |

The distance factor is (-25 - -10) / (100 - 10) ~= -0.167, the horizontal exceeding speed factor is (-25 - -10) / 2 ~= -7.5, the vertical exceeding speed factor is (-25 - -10) / 4 ~= -3.75 and the base factor is -10 - 10 * (-0.167) ~= -8.33

The parameter vector will be
```yaml
    hCrashedOutOfPlatform:
      base: -8.33
      distance: -0.167
      hspeed: -7.5
    vCrashedOutOfPlatform:
      base: -8.33
      distance: -0.167
      vspeed: -3.75
```

### Out of fuel reward

In case of out of fuel we penalize both the distance from the platform and the height from ground.

The best case is to fly as long as possible to arrive to the platform at hight tending to 0m.
In such case the sum of rewards of flying steps is 244 * (-0.1) ~= -24 units.
Under this condition we want the return be less the the return of crash at 100m from platform at maximum speed that is _**-45 units**_.
The reward shall be -45+24 ~= -21 units

Than we impose that the difference of reward due to the distance be comparable to the one of landing out of platform, that is -15 units and be the same for the penalty factor due to the height.
The rewards are

|Height | 0m from platform  | 100m from platform |
|-------|-------------------|--------------------|
| 0 m   | -21 units         | -36 units          |
| 150m  | -36 units         | -51 units          |

The returns will be

|Height | 0m from platform  | 100m from platform |
|-------|-------------------|--------------------|
| 0 m   | -45 units         | -60 units          |
| 150m  | -60 units         | -75 units          |

The distance factor is (-60 - -45) / 100 ~= -0.15, the height factor is (-60 - - 45) / 150 ~= -0.1 and the base factor is -45

The worst case is when the shuttle flies from the farhest location ascending to the highest height.
The final reward is -21 + (324 - 10) / (100 - 10) (-15) - 15 ~= -88 units.
The return is 244 * (-1) - 88 ~= _**-332 units**_.

The parameter vector will be
```yaml
    outOfFuel:
      base: -45
      distance: -0.15
      height: -0.1
```

### Out of range reward

The out of range case happend flying up to the max height thea is 150m or vertically to the nearest boundary edge at 500m from the platform.

At horizontal speed of 3 m/s and starting from the farhest location from the platform 100m the shuttle takes (500 - 100) * 4 / 3 ~= 533 steps therfore unattainable due to insufficient fuel.
The only way to reach the out of range is by flying too high.
In this case we want penalize the distance from the platform.
Flying upward at vertical speed of 6 m/s from the highest location of 100m the shuttle takes (150 - 100) * 4 / 6 ~= 33 steps.
The flying return is 33 * (-0.1) ~= -3 units. In this case we want a return less than the return of out of fuel that is -45 units.
Let us assume it be _**-50 units**_, the reward shall be -50+3 ~= -47.

If the shuttle starts at the lowest height of 80m it takes (150 - 80) * 4 / 6 ~= 47 steps and the flying return is 47 * (-0.1) ~= -5 steps
The return is -5 - 47 ~= _**-52 units**_.

Starting from the farhest location at 141m from the platform and altitude of 80m, flying toward the platform at hoizontal speed of 3 m/s the shuttle leaves the area at 141 - 3 * 47 / 4 ~= 106m from platform

We keep the same penalty factor due to distance of -15 units for 106m.
The rewards are

| Distance | Rewards |
|----------|---------|
| 0m       | -47     |
| 106m     | -62     |

The return at 106m is -5 - 62 ~= _**-67 units**_.

The distance factor is (-62 - 47) / 106 ~= -0.142 and the base factor is -47.

The worst case is when the shuttle exit at farhest location using all the available fuel starting from the farhest location at 141m.
It flies to 141 + 244 * 3 / 4 ~= 324m from the platform.
The rewards is 324 * (-15) / 106 - 47 ~= -93 units and the return is 244 * (-1) -93 ~= _**-337 units**_

The parameter vector will be
```yaml
    outOfRange:
      base: -47
      distance: -0.142
```

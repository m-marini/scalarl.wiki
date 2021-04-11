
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

### Landed reward

In case of landed on the platform we what the total return be positive.

Let it be at least _**+1 unit**_ in the worst case when the shuttle uses all the fuel.

To have such result we need a final rewards of +51 unit in case of landed in the platform.

The final results are _**+32 unites**_ in case of farhest initial location and _**+46 units**_ in case of nearest initial location.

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
| 10m                    |  -10 units |
| 100m                   |  -25 units |

The worst case is when the shuttle uses all the fuel flying opposite the platform.
The final distance is 244 * 3 / 4 + 141 ~= 324m, the rewards is (324 - 10) * (-25+10) / (100 - 10) -10 ~= -62 units and a final return of -62 + 244 *(-1) = _**-306 units**_.

***

 the fastest and longest flying path to land out of platform.

The fast way to reach the land is to descend at maximum vertical speed of 6 m/s so the minimum time to reach the land at the lowest starting height of 80 m is 13 seconds equivalent to 52 steps.
The longest way to reach the land is to use all the available fuel.

We want the maximum return be equal to the return for the longest best path of the previuos status of crashing on the platform at the maximum speed.

We define the return as in following table

| Flying return      | Landing reward by distance | Base reward | Return |
|--------------------|----------------------------|-------------|--------|
| Shortest path (-5) | 10m (-3)                   | -21         | -29    |
| Longest path (-49) | 10m (-3)                   | -21         | -73    |
| Shortest path (-5) | 100m (-47)                 | -21         | -73    |
| Longest path (-49) | 100m (-47)                 | -21         | -100   |

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -21       # (-24 - -0.3 * 10)
      distance: -0.3  # (-56 - -29) / (100 - 10)
```

### Crashing out of platform reward

In case of crash out of platform we penalize the distance from the platform and the extceeding speed.

We want the maximum return be equal to the return for the shortest best path of the previuos status of landing out of platform at the maximum distance.

The returns will be

| Flying return      | Landing reward by distance | Exceeding speed reward | Base | Return |
|--------------------|----------------------------|------------------------|------|--------|
| Shortest path (-5) | 10m (-3)                   | none (0)               | -48  | ​-56    |
| Shortest path (-5) | 10m (-3)                   | maximum (-30)          | -48  | ​-86    |
| Shortest path (-5) | 100m (-30)                 | none (0)               | -48  | -83    |
| Shortest path (-5) | 100m (-30)                 | maximum (-30)          | -48  | -113   |
| Longest path (-49) | 10m (-3)                   | none (0)               | -48  | -100   |
| Longest path (-49) | 10m (-3)                   | maximum (-30)          | -48  | -130   |
| Longest path (-49) | 100m (-30)                 | none (0)               | -48  | -127   |
| Longest path (-49) | 100m (-30)                 | maximum (-30)          | -48  | -157   |

The parameter vector will be
```yaml
    hCrashedOutOfPlatform:
      base: -48
      distance: -0.3 # -(30-3) / (100 - 10)
      hspeed: -15    # -30 / 2
    vCrashedOutOfPlatform:
      base: -48
      distance: -0.3 # -(900 - 90) / (100 - 10)
      vspeed: -7.5   # -30 / 4
```

### Out of fuel reward

In case of out of fuel we penalize the distance from the platform and the height from ground.

We need to compute the highest and the lowest return for flying path to run out of fuel.
To run out of fuel we must fly for the maximum available fuel that is 250 steps.
At maximum reward of -0.1 units the return is -25 units and at a minimum rewards of -1 units it is -250 units

We want the return at shortest best path at 10m from the platform and 0m height be equal to the return for the shortest best path of the previuos status of crashing out of platform at the same distance and maximum exceeding speed.

The returns will be

| Flying return       | Landing reward by distance | Height     | Base | Return |
|---------------------|----------------------------|------------|------|--------|
| Higher return (-25) | 10m (-3)                   | 0m (0)     |      | -86    |
| Higher return (-25) | 10m (-3)                   | 100m (-30) |      | -86    |
| Higher return (-25) | 100m (-30)                 | 0m (0) |      |        |
| Higher return (-25) | 10m (-3)                   | 0m (0) |      | -86    |
| Higher return (-25) | 100m (-30)                 | 0m (0) |      |        |


If we run out of fuel we have flown for 270 steps.

At a minimum reward of -0.1 units per step and a maximum reward of -1 per steps the total return is between -27 and -270 units.

We want to penalize the distance from platform and the altitude to have a minumim return of -360 (doubled minimum return of crashing out of platform) at a distance from platform of 0m and height of 0 m and -3600 at a distance of 100m plus -3600 at an altitude of 150m.

The reward should be 333 (-360-(-27)) at a distance of 10m and altitude of 0m and 3573 at distance of 100m amd 3600 at altutde of 150m.


The totol return will be between -360 and -3870 (-270-3600) units.

The parameter vector will be
```yaml
    outOfFuel:
      base: -333     # -360 -(-27)
      distance: -36  # 3600 / 100
      height: -24    # 3600 / 150
```

### Out of range reward

---
>
> _Return to be normalized to the equivalent flying states return_
---

The fastest case to run out of range is to fly faster to boundary area when the shuttle is nearest the boundary horizontally at 400 m (500 - 100) or verticaly at 50m (150 - 100).
Running horizontaly at 3 m/s it takes 133 seconds (400 / 3) seconds exceeding the fuel autonomy so it cannot be possible.
Running vertically at 6 m/s it takes 8.3 (50 / 6) seconds equivalent to 33 steps.
At a minimal reward of -0.1 units per step the minimum return is -3.3 units
The maximum time to exit from area is the automony of 270 steps that at a maximum reward of 1 units per steps has a return of -270 units.

We want to penalize the distance from platform and the altitude to have a minimum return of -500 unit at a distance of 0m and 5000 unit at distance of 100 m.

The reward should be -497 (-500 - (-3)) at distance 0 and -4997 (-5000 - 3) at distance 100 m.

The parameter vector will be
```yaml
    outOfRange:
      base: -497
      distance: -45  # (-5000 - (-500)) / 100
```

Summarizing the final returns are

|States                                                                   |    |   |    |     |     |
|-------------------------------------------------------------------------|----|---|----|-----|-----|
| Fastest land                                                            | 55 |   |    |     |            
| Slowest land                                                            |    | 1 |    |     |            
| Shortest crash on platform, no exceeding speed                          |    |   | -1 |     |
| Longest crash on platform, max exceeding speed                          |    |   |    | -29 |
| Shortest land out of platform, 10m from platform                        |    |   |    | -29 |
| Shortest land out of platform, 100m from platform                       |    |   |    |     | -73 |
| Shortest crash out of platform, 10m from platform, no exceeding speed   |    |   |    |     | -73 |
| Shortest crash out of platform, 100m from platform, max exceeding speed |        |
| Out of fuel, 10m from platform,  0m height                              |        |
| Out of fuel, 100m from platform,  100m height                           |        |
| Out of area, 0m from platform                                           |        |
| Out of area, 100m from platform                                         |        |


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

In flying condition we want a base negative reward of -0.1 units when the shuttle fly toward the platform and a reward of -1 unit if it flies in the opposite direction.

When the shuttle starts from the nearest location it is at 80 meter vertically over the platform and at a vertical speed of 6 m/s it takes about 13 seconds to land, equivalent to 50 steps.
When the shuttle starts from the farhest location it is at 141 meters far away the platform and at a horizontal speed of 3 m/s it takes about 47 seconds to reach the platform equivalent to about 190 steps.

In the best cases the total return is between -19 and -5 units

Adding a contingency of about 30% to allow the approaching and landing maneuvers equivalent to about 60 steps and supposing the the reward during this phase be -0.5 (the midlle value in the range as in a spiral descendant trajectory) we should have an additional return of about -30 units.
In total we need an autonomy of 250 (60+190)

The worst case the total return is -49 (-19 -30) units

| Flying return         | Return |
|-----------------------|--------|
| Shortest best path    | -5     |
| Longest best path     | -19    |
| Full fuel consumption | -49    |

The parameter vector is
```yaml
    flying:
      base: -0.55
      direction: 0.45
```

### Landed reward

In landed state we define to have at least a final return of 1 unit. The reward therfore should be 60.

The total return should be between 1 (60-59) and 55 (60-5) units.

```yaml
    landed:
      base: 60
```

### Crashing on platform reward

Let's order the final bad states by severity:

| States                                       | Severity |
|----------------------------------------------|----------|
| HCrashedOnPlatform, VCrashedOnPlatform       | Low      |
| LandedOutOfPlatform                          | ...      |
| VCrashedOutOfPlatform, HCrashedOutOfPlatform | ...      |
| OutOfFuel                                    | ...      |
| OutOfRange                                   | High     |

In case of crashing on platform we penlize the exceeding speed.

Let's consider the return of best flying cases the (-19 ... -5)

We would like that the final return for such cases and no vertical exeeding be shifted to the maximuom of -1 units ( -15 ... -1) and we want and additional penalty in case of exceeding speed of -10 units.

The final reward therefore should be 4 for no exceeding speed and -10 for the maximum exceeding speed with a range of 14 units.

The final returns are

| Flying return           | Crash reward              | Base reward | Return |
|-------------------------|---------------------------|-------------|--------|
| Shortest best path (-5) | No exceeding speed (0)    | 4           | -1     |
| Longest best path (-19) | No exceeding speed (0)    | 4           | -15    |
| Shortest best path (-5) | Max exceeding speed (-15) | 4           | -15    |
| Longest best path (-19) | Max exceeding speed (-15) | 4           | -29    |
| Worst path (-49)        | Max exceeding speed (-15) | 4           | -59    |

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      base: 4
      hspeed: -7 # -14 / 2
    vCrashedOnPlatform:
      base: 4
      vspeed: -3.5  # -14 / 4
```

### Landing out of platform reward

In case of landing out of platform we penlize the locations as far away from the platform.

We need to compute the fastest and longest flying path to land out of platform.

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

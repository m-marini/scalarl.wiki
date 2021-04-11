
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

Let the reward toward the platform be -0.1 and the opposite be -1.
We compute the sum of the rewards assuming the shuttle follows the direct path to the platform.
The best initial position is over the platform at the minimum hight of 80m.
The shuttle should just descend as fast as possible to the platform.
At a vertical speed of 6 m/s the time taken to descend is 80 * 4 / 6 = 53 steps.
The sum of rewards is than 53 * (-0.1) ~= **5** units.

The farhest initial positions are at one of the four cornersaf initial area at 100 * 1.41 = 141m from platform.
From then the shuttle should move toward the platform at maximum horizontal speed of 3 m/s, therfore it takes 141 * 4 / 3 = 188 steps.
The sum of rewards is than 188 * (-0.1) ~= **19** units.
 
We can estimate the necessary fuel to land from any initial position by adding a contingency of 30% to the fuel necessary to land from the farhest location, that is 188 * 1.3 = 244 units.
The worst flying case is when the shuttle uses all the available fuel for example flying in a circulary path directing to a orthogonal direction to the platform at a rewards of -0.55 units/step. The final return is -19 + (244-188) * (-0.55) = **-50** units.

***


In fflyirng coondmiti on we  penalize the mpoving laway the platform.a

When thte shfuttle flies toward the platform a fnegoative reward of -0.1 units is given on the other side when the shuttle fly opposite the platform a reward of -1 unit is given.

The best initial conndition is when the shuttle is vertically above the platform at the minimum hight of 80m.
At a vertical speed of 6 m/s the shuttle takes about 13 seconds to land, equivalent to 50 steps and a return of -5 (-0.1 * 50) units.

The worst initial condition is when the shuttle is at (100m,100m) corners at a distance of 141 meters far away the platform.
At a horizontal speed of 3 m/s it takes about 47 seconds to reach the platform equivalent to about 190 steps and a return of -19 (-0.1 * 190) units.

To compute the fuel necessary to land we add a contingency of 30% equivalent to 60 steps to the maximum landing time to allow the manovers the gives a maximim flying time of 250 (190 * 1.3) steps.

| Flying path | Return |
|-------------|--------|
| Shortest    | -5     |
| Longest     | -19    |

The parameter vector is
```yaml
    flying:
      base: -0.55
      direction: 0.45
```

### Landed reward

The worst case of landing is when the shuttle start at the farhest corner from platform, flies to the platform and usees all the contingency time flying ortogonally the platform in circle.

In such case the flying return is the longhest path retorn plus the sum of rewards flying in circle (-0.55) equals to -52 units (-19 - 0.55 * 60)

In landed state we define to have at least a final return of 1 unit. The reward therfore should be 53.

The total return should be between 1 (-52 + 53) and 55 (-5 + 52) units.

| Landed cases  | Return |
|---------------|--------|
| Shortest path | 47     |
| Longest path  | 34     |
| Worst path    | 1      |

The parameter vector is
```yaml
    landed:
      base: 53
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

The best case is when the shuttle starts over the platform and land at platform at an exceeding speed near 0 m/s.
In this case we want the return be -1 unit so the reward must be 4.

If the shuttle starts from the farhest position from the platform and land at platform at an exceeding speed near 0 m/s the return is -15 units (-19+4).

In case of starts over the platform and land at max exceeding speed we want the return -15 units be the same of previous case.
The rewards range for exceeding speed is -14 units.

If the shuttle starts from the farhest position from the platform and land at platform at max exceeding speed the return is -29 units (-19 + 4 -14).

The land at no exceedeing speed for the flying case is -48 (-52 + 4)

The land at max exceedeing speed for the flying case is -61 (-52 + 4 -14)

The final returns are

| Flying return           | Crash reward              | Base reward | Return |
|-------------------------|---------------------------|-------------|--------|
| Shortest best path (-5) | No exceeding speed (0)    | 4           | -1     |
| Longest best path (-19) | No exceeding speed (0)    | 4           | -15    |
| Shortest best path (-5) | Max exceeding speed (-15) | 4           | -15    |
| Longest best path (-19) | Max exceeding speed (-15) | 4           | -29    |
| Worst path (-49)        | Max exceeding speed (-15) | 4           | -48    |
| Worst path (-49)        | Max exceeding speed (-15) | 4           | -61    |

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

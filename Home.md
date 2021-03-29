The objective of this study is to verify the capacity of solving non linear problem with the computational approach and Artificial Neural Network described in the Reinforcement Learning book by Richard S. Sutton and Andrew G. Barto.

### The game

The game consists of a space shuttle that should land within a specific area by controlling the jet thrusters oriented in the 3D spaces.
The shuttle position and speed is determined by simplified classical gravitational principles: gravity, inertia and accelerations due to jet thrusters.
The status of the game is given by shuttle position, velocity and fuel available.

At each step the cruise computer processes the status data and sends the information to agent about:
* the platform direction,
* the height of shuttle from the ground,
* the horizontal speed
* the horizontal speed direction
* the vertical speed

The agent selects the flight parameter as 
* optimal horizontal speed direction
* optimal horizontal speed
* optimal vertical speed.

The cruise computer processes these information to control jet thrusters, then the simulator of environment computes the next position, speed and fuel availability producing the next status of the game and produce the reward signal to agent.

The episode ends when the shuttle touches the ground, if the shuttle speed (horizontal or vertical) exceeds the landing limits ( 1 m/s, -4 m/s) the shuttle crashs. If the shuttle position is out of the platform area (< 10m from point [0, 0]) the shuttle has lost. If the shuttle position is in the platform area the shuttle lands saftly.
If the shuttle flies out af of predefined area (|x| > 500m or |y| > 500m or z > 100m ) or runs out of fuel the shuttle is lost.

The simulation then restarts from a new random inital position.

### Actions

The agent controls the optimal speed by defining the direction, the horizontal speed and the vertical speed.
There are three action signals
* `alpha` direction is the angle in RAD with x axsis in the range (0, 6.28)
* `voh` the horizontal speed in m/s in the range (0, 3)
* `voz` the vertical speed in m/s in the range (-6, 6)

The cruise computer processes the optimal speeds and generates the jet thrusters acceleration:
* `Jetx` jet thruster acceleration in m/s^2 in the range (-1 , 1)
* `Jety` jet thruster acceleration in m/s^2 in the range (-1 , 1)
* `Jetz` jet thruster acceleration in m/s^2 in the range (0 , 3.2)

```
vox = voh cos(alpha)
voy = voh sin(alpha)

Jetx = (vox - vx(t)) / dt
Jety = (voy - vy(t)) / dt
Jetz = (voz - vz(t)) / dt - g

Jetx = clip(Jetx, -1, 1)
Jety = clip(Jety, -1, 1)
Jetz = clip(Jetz, 0, 3.2)
```

The acceleration, speed and position of shuttle is computed as:
```
ax = Jetx
ay = Jety
az = Jetz + g

vx(t+1) = vx(t) + ax dt
vy(t+1) = vy(t) + az dt
vz(t+1) = vz(t) + az dt

x(t+1) = x(t) + vx(t+1) dt
y(t+1) = y(t) + vy(t+1) dt
z(t+1) = z(t) + vz(t+1) dt

dt = 0.25 seconds
```

### Rewards

A reward system framework is necessary to better address the long term reward problem.

The reward should consider the distance from the platform and the speed of shuttle.
In particolar the reward should penalize
- the horizontal distance from the platform (0, 0, 0)
- the height
- speed directions opposite the platform direction
- horizontal speeds exceeding the optimal horizontal speed 
- vertical speeds exceeding the optimal vertical speed

The rewards is computed by scalar product between a status vector and a status parameter vector

The status vector vector is composed by
- unit
- rho factor
- horizontal distance between shuttle and platform
- height of shuttle from ground
- deltav factors

The rho factor is the scalar product between the shuttle horizontal speed versor and the platform direction versor
```
rho = - (v . r) / (|v| |r|)
```
* `r` is the shuttle position 
* `v` is the shuttle speed

The deltav factor is the exceeding speed from the optimal landing speed
```
deltav = (dvh, dvz)
dvh =  max( |vh - vh0| - vhr, 0 
vh0 = (vhmin + vhmax) / 2
vhr = (vhmax - vhmin) / 2
dvz =  max( |vz - vz0| - vzr, 0 
vz0 = (vzmin + vzmax) / 2
vzr = (vzmax - vzmin) / 2

    \         /
     \       /
------+-----+------>
      |     |
    min     max

```

vhmin, vhmax is optimal range for horizontal speed
vzmin, vzmax is optimal range for vertical speed

The status parameter vector is a parameter vector base on status code
Status code are:
- Flying
- Landed
- LandedOutOfPlatform
- VCrashedOnPlatform
- VCrashedOutOfPlatform
- HCrashedOnPlatform
- HCrashedOutOfPlatform
- OutOfFuel
- OutOfRange

The final reward is the linear combination of the status vector and the status parameters
```
r = 1 * p1(s) + rho * p2(s) + hd * p3(s) + z * p4(s) + dvh * p5(s) + dvz * p6(s)
```

### Flying reward

In flying condition we want a base negative reward of -0.1 units when the shuttle fly toward the platform and a reward of -1 unit if it fly in the opposite direction therefore we define the parameter vector as
```yaml
    flying:
      base: -0.55
      direction: 0.45
```

When the shuttle starts from the nearest location it is at 80 meter vertically over the platform and at a vertical speed of -6 m/s it takes about 13 seconds to land equivalent to 50 steps.
When the shuttle starts from the farhest location it is at 141 meters far away the platform and at a speed of 3 m/s it takes about 47 seconds to reach the platform equivalent to about 190 steps.
The total undisconted return should be between -5 and -19 units.

Adding a contingency of about 20 seconds to allow the approaching and landing maneuvers equivalent to 80 steps and supposing the the reward during this phase be -0.5 (the midlle value in the range) we should have additional -40 units on the return.
In total we need an autonomy of 67 seconds equivalent to 270 steps.

The total return should be between -45 and -59 units

### Landed reward

In landed state we define to have at least +1 return so the parameter vector is

The total return should be between 1 and 15

```yaml
    landed:
      base: 60
```

### Crashing on platform reward

Let's define an ordering for the bad cases from the less worse to the worst

- HCrashedOnPlatform, VCrashedOnPlatform
- LandedOutOfPlatform
- VCrashedOutOfPlatform, HCrashedOutOfPlatform
- OutOfFuel
- OutOfRange

In case of crashing on platform we penlize the exceeding speed by adding a reward of 0 if no exceeding speed and rewards equal to the minimum return of flying states of -45 units in case of vertical exeeceding speed of -4m/s (max speed - optimal) and -45 units in case of horizontal exeeceding speed of 2m/s.
The totol return will be between -45 and -104 (-59 - 45) units.

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      hspeed: -22.5
    vCrashedOnPlatform:
      vspeed: -12.25
```

### Landing out of platform reward

The fast way to reach the land is to fall at maximum vartical speed of -6 m/s so the minimum time to reach the land at the minimum starting heihgt of 80m ad is 13 seconds equivalent to 52 steps.
The longer way to reach the land is to use all the fuels equivalent to 270 steps.
At a minimum reward of 0.1 units per step and at a maximum reward of -1 unit per step, the final return can be estimated between to -5.2 (52*-0.1) and -270 (270 * -1) units.

In case of landing out of platform we penlize the locations far away the platform in order to have a minimum return equal to the flying states return -45 units when the location is 10m far away and -90 units when the location is 100m away the platform.

The reward should be -40 (-45 - -5) at 10m and -85 (-90--5) at 100m

The return is between -45 and -355 (-85-270) units. 

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: -35       # (-40 - -0.5 * 10)
      distance: -0.5  # -(85 - 40) / (100 - 10)
```

### Crashing out of platform reward


---
>
> _Return to be normalized to the equivalent flying states return_
---

In case of crash out of platform we penalize the distance from the platform as in the landing out of platform and add an additional reward of -90 (the minimum return of landing out of platform) in case of no exceeding speed and -900 in case of maximum exceeding speed.

The totol return will be between -180 (-90-90) and -2070 (-1170-900) units.

The parameter vector will be
```yaml
    hCrashedOutOfPlatform:
      base: -85     # -90 - (-5 -90) + -90
      distance: -9  # -(900 - 90) / (100 - 10)
      hspeed: -405  # -(900-90) / 2
    vCrashedOutOfPlatform:
      base: -85     # -90 - (-5 -90) + -90
      distance: -9  # -(900 - 90) / (100 - 10)
      vspeed: -202  # -(900-90) / 4
```

### Out of fuel reward

---
>
> _Return to be normalized to the equivalent flying states return_
---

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

### Signals

The game has different ways of presenting the game status to the agent.
In any case, we start from a basic vector in six dimensions where they are represented:
- the direction of the platform (RAD)
- the direction of the horizontal speed (m/s)
- the distance from the platform (m)
- the height of the shuttle (m)
- the horizontal speed (m/s)
- the vertical speed (m/s)

The signal is then normalized in the range -1, 1 depending on the range specific for each dimension.
Il segnale viene poi normalizzato nell'intervallo -1, 1 secondo negli intervalli di valori specifici di ogni dimensione
| Signal             | Range           |
|--------------------|----------------:|
| Platform direction | -3.14, 3.14 RAD |
| Speed direction    | -3.14, 3.14 RAD |
| Platform distance  |         0, 64 m |
| Height             |         0, 16 m |
| H Speed            |        0, 8 m/s |
| V Speed            |     -16, 16 m/s |

#### Contiunous signals

The continuous signals consists in the normalized vector

| Offset | Signal             |
|-------:|--------------------|
|      0 | Platform direction |
|      1 | Speed direction    |
|      2 | Platform distance  |
|      3 | Height             |
|      4 | H Speed            |
|      5 | V Speed            |

#### Tiles Signals

The tile signals is base on 32 tiles with 2 possible values producing a binary vector of 32 * 2^6 = **2048** dimensions.
This corse coding allow to recognize states within the precision of 1/32 of the range:
| Signal             | Precision             |
|--------------------|----------------------:|
| Platform direction | 0.196 RAD (11.25 DEG) |
| Speed direction    | 0.196 RAD (11.25 DEG) |
| Platform distance  |                   2 m |
| Height             |                 0.5 m |
| H Speed            |              0.25 m/s |
| V Speed            |                 1 m/s |

#### Hashed Tile Signals

The hash tiles signals use the coding of tiles signal but reduce the number of possible value hashing them to **300**.
This technique allows to reduce the number of input dimensions but aggregate different states reducing the precision.

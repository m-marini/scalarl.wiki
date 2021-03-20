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
In total we need an autonomy of 67 seconds equivalent to 270 steps- 

The total undisconted return should be between -45 and -59 units

In landed state we define to have at least +1 return so the parameter vector is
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
- OutOfArea

In case of crashing on platform we penlize the exceeding speed to have a lower return then the landing status so we add a reward of 45 if no exceeding speed and rewards of 450 units in case of vertical exeeceding speed of -4m/s (real - optimal) and 450 units in case of horizontal exeeceding speed of 2m/s.
The totol return will be between -90 and -509 units.

The parameter vector will be
```yaml
    hCrashedOnPlatform:
      base: -45
      hspeed: -202
    vCrashedOnPlatform:
      base: -45
      vspeed: -101
```

### Landing out of platform reward

The fast way to reach the land is to fall at maximum speed vertically so the minimum time to reach the land is 80/6 = 13 sec exuivalent to 53 steps.
The longer way to reach the land is to use all the fuels equivalent to 270 steps ad the final return can be estimated to -135 units.

In case of landing out of platform we penlize the locations far away the platform in order to have 0 additional reward when the location is 10m far away and -400 unit when the location is 100m away the platform.
The return should be between -135 and -535 units.

The parameter vector will be
```yaml
    landedOutOfPlatform:
      base: 44
      distance: -4.44
```

### Crashing out of platform reward

In case of crash out of platform we penalize the distance from the platform as in the landing out of platform and add an additional reward of -45 unit in case of no exceeding speed and -450 in case of maximum exceeding speed 

The totol return will be between -180 and -985 units.

The parameter vector will be
```yaml
    hCrashedOutOfPlatform:
      base: -1
      distance: -4.44
      hspeed: -202
    vCrashedOutOfPlatform:
      base: -1
      distance: -4.44
      vspeed: -101
```

### Out of fuel reward

### Out of area reward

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

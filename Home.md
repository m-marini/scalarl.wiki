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
Jety = (vox - vx(t)) / dt
Jetz = (vox - vx(t)) / dt - g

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

For each state $ s $ we define the reward as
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

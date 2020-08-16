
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

The acceleration, speed and position of shuttle is computed:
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

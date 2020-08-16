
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

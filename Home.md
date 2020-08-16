The objective of this study is verify the capacity of solving non linear problem with the computational approach and Artificial Neural Network described in the Reinforcement Learning book by Richard S. Sutton and Andrew G. Barto.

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

The agent computes the flight parameter as 
* optimal horizontal speed direction
* optimal horizontal speed
* optimal vertical speed.

The cruise computer process these information to control jet thrusters, then the simulator of environment computes the next position, speed and fuel availability producing the next status of the game and produce the reward signal to agent.

The episode can end when the shuttle touched the ground, if the shuttle speed (horizontal or vertical) exceeds the landing limits the shuttle crashed. If the shuttle position is out of the platform area the shuttle has lost. If the shuttle position is in the platform area the shutle landed saftly.
If the shuttle flies out af of specific area or runs out of fuel the shuttle is lost.

The simulation then restarts from a new random inital position.

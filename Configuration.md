The configuration file is a YAML file that define the simulation parameters.

## Version 5

- **`version`**: Define the configuration file version
- **`env`**: Environment parameters
  - **`dt`**: Simulation time intrval in seconds
  - **`g`**: Gravity acceleration m/s^2
  - **`fuel`**: Initial fuel level
  - **`initialLocationRange`**: Array of 3 ranges for initial location
    - [...] x coordinate ranges (m)
    - [...] y coordinate range (m)
    - [...] z coordinate range (m)
  - **`spaceRanges`**: Array of 3 ranges for space limits
    - [...] x coordinate ranges (m)
    - [...] y coordinate range (m)
    - [...] z coordinate range (m)
  - **`landingRadius`**: Maximun landing distance from platform in meters
  - **`landingSpeedLimits`**: Array of maximum landing speeds (horizontal, vertical) in m/s
  - **`optimalSpeedRanges`**: Array of optimal landing speed ranges
    - [...] horizontal optimal landing speed range m/s
    - [...] vertical optimal landing speed range m/s
  - **`jetAccRange`**: Array of 3 thruster acceleration range (x,y,z)
    - [...] x coordinate acceleration (m)
    - [...] y coordinate acceleration (m)
    - [...] z coordinate acceleration (m)
  - **`rewards`**: Set of reward parameters per status
    - **`landed`**: Set of parameters when landed
      - **`base`**: Base reward
      - **`direction`**: rho factor (scalar product between versors of shuttle direction and plattform direction)
      - **`distance`**: distance factor in 1/m
      - **`height`**: height factor in 1/m
      - **`hSpeed`**: horizontal exceeding speed factor in s/m
      - **`vSpeed`**: vertical exceeding speed factor in s/m
    - **`hCrashedOnPlatform`**: Set of parameters when horizontally crashed on platform
      - ...
    - **`vCrashedOnPlatform`**: Set of parameters when vertically crashed on platform
      - ...
    - **`landedOutOfPlatform`**:
      - ...
    - **`hCrashedOutOfPlatform`**: Set of parameters when horizontally crashed out of platform
      - ...
    - **`vCrashedOutOfPlatform`**: Set of parameters when vertically crashed out of platform
      - ...
    - **`outOfRange`**: Set of parameters when out of range
      - ...
    - **`outOfFuel`**:
      - ...
    - **`flying`**:
      - ...
  - **`actionDimensions`**: number of dimension of actions
  - **`encoder`**: `LanderContinuous` continuous signal encoder
  - **`encoder`**: `LanderTiles` tiles signal encoder
  - **`hash`**: number of hash of tiles signal encoder
  - **`signalRanges`**: Array of 6 signal ranges of encoder
    - [...]: platform direction range (DEGs)
    - [...]: speed direction range (DEGs)
    - [...]: platform distance range (meters)
    - [...]: height range (meters)
    - [...]: horizontal speed range (m/s)
    - [...]: vertical speed range (m/s)
  - **`agent`**: Set of agent parameters
    - **`type`**: (`ActorCritic`) Actor type
    - **`avgReward`**: initial average reward
    - **`rewardDecay`**: reward decay factor
    - **`valueDecay`**: value decay factor
    - **`rewardRange`**: the range of action advantage or action value
  - **`network`**: Set of ANN parameters
    - **`seed`**: Random generator seed
    - **`activation`**: (**`SOFTPLUS`**) output activation function
    - **`numHiddens`**: Array of hiddedn layer size
    - **`shortcuts`**: Array of shortcuts for residual network (from, to)
    - **`updater`**: `Sgd` Updater function
    - **`learningRate`**: Learning rate
    - **`maxAbsGradients`**: Maximum gradient value
    - **`maxAbsParameters`**: Maximum weight value
    - **`dropOut`**: Drop out factor
  - **`actors`**: Array of actor parameters (3 actors: horizontal direction, horizontal speed, vertical speed)
    - **`type`**: `PolicyActor` Type of actor
    - **`noValues`**: Number of values
    - **`range`**: Array of output ranges
        - [...]
    - **`alpha`**: Alpha parameter
    - **`prefRange`**: Array of preference ranges (in SOFTMAX value)
        - [...]
    - **`type`**: `GaussianActor`
      - **`alphaMu`**: Alpha mu
      - **`alphaSigma`**: Signa mu
      - **`muRange`**: Array of mu ranges
      - **`sigmaRange`**: Array of sigma ranges
    - ...
  - **`planner`**: Set of priority sweeping planner parameters
    - **`planningSteps`**: Number steps to learn by plan
    - **`threshold`**: Threashold of priority to add sample into priority queue
    - **`minModelSize`**: Low water level of planner model
    - **`maxModelSize`**: High water level of planner model
    - **`stateKey`**: Set of status encoder parameter (6 dimensions: see signalRanges)
      - **`type`**: `Binary` Binary vector encoder (binary vector)
      - **`type`**: `Discrete` Discrete vector encoder (integer vector)
      - **`type`**: `NormalTiles` normal tiles encoder range (-1,1) vector
      - **`noTiles`**: Array of number of tiles for each dimension
      - **`type`**: `Tiles` range tiles encoder
      - **`noTiles`**: Array of number of tiles for each dimension
      - **`ranges`**: Array of ranges for each dimension
    - **`actionsKey`**: Set of action encoder parameter (3 dimensions: see actors)
      - ... See stateKey encode types
  - **`session`**: Set of session parameters
    - **`numSteps`**: Number of steps
    - **`seed`**: Random generator seed
    - **`kpisOnPlanning`**: true to dump kpi on planning

Example:

```yaml
---
version: "5"
env:
  dt: 0.25
  g: 1.6
  fuel: 300
  initialLocationRange:
    - [-100, 100]
    - [-100, 100]
    - [100, 100]
  spaceRanges:
    - [-500, 500]
    - [-500, 500]
    - [0, 150]
  landingRadius: 10
  landingSpeedLimits: [2, -4]
  optimalSpeedRanges:
   - [0, 1]
   - [-2, -2]
  jetAccRange:
    - [-1, 1]
    - [-1, 1]
    - [0, 3.2]
  rewards:
    landed:
      base: 100
    hCrashedOnPlatform:
      base: 100
      hSpeed: -5
    vCrashedOnPlatform:
      base: 100
      vSpeed: -0.125
    landedOutOfPlatform:
      base: -30
      distance: -0.3
    hCrashedOutOfPlatform:
      base: -30
      distance: -0.3
    vCrashedOutOfPlatform:
      base: -30
      distance: -0.3
    outOfRange:
      base: -100
      distance: -0.3
      height: -0.3
    outOfFuel:
      base: -100
      distance: -0.3
      height: -0.3
    flying:
      base: -11
      direction: 10
      hSpeed: -3
      vSpeed: -1
  actionDimensions: 3
  encoder: LanderContinuous
  signalRanges:
    - [-3.14, 3.14]
    - [-3.14, 3.14]
    - [0, 64]
    - [0, 16]
    - [0, 8]
    - [-16, 16]
agent:
  type: ActorCritic
  avgReward: -14
  rewardDecay: 0.999
  valueDecay: 0.99
  rewardRange: [-100, 100]
  network:
    seed: 1234
    activation: SOFTPLUS
    numHiddens:
    - 100
    - 30
    - 30
    shortcuts:
      - [ 1, 4 ]
    updater: Sgd
    learningRate: 3000e-3
    maxAbsGradients: 100
    maxAbsParameters: 10e3
    dropOut: 0.8
  actors:
    - type: PolicyActor
      noValues: 8
      range: 
        - [0, 6.09]
      alpha: 100e-3
      prefRange:
        - [-2.4, 2.4]
    - type: PolicyActor
      noValues: 3
      range:
        - [0, 3]
      alpha: 100e-3
      prefRange:
        - [-2.4, 2.4]
    - type: PolicyActor
      noValues: 5
      range:
        - [-6, 6]
      alpha: 100e-3
      prefRange:
        - [-2.4, 2.4]
session:
  numSteps: 30000
  seed: 1234
  kpisOnPlanning: true
```

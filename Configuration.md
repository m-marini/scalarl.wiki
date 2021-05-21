The configuration file is a YAML file that define the simulation parameters.

## Version 6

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
    - **`modelPath`**: Path of network model of agent to load
    - **`avgReward`**: initial average reward
    - **`rewardDecay`**: reward decay factor
    - **`valueDecay`**: value decay factor
    - **`rewardRange`**: single element array with the range of action advantage or action value
    - **`stateEncoder`**: state encoder
      - **`ranges`**: Array of ranges for each dimension
      - **`type`**: `Continuous` continuous state encoder
      - **`type`**: `Tiles` tiles state encoder the state is coded as overlapping tiles features
      - **`noTiles`**: Array of number of tiles for each dimension
      - **`type`**: `Discrete` discrete state encoder (each dimension value is coded as a discrete value)
      - **`noValues`**: Array of number of value for each dimension
      - **`type`**: `Features` features state encoder (each non overlapping tiles is coded as a feature in a binary vectors)
      - **`noValues`**: Array of number of value for each dimension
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
      - **`noValues`**: Array of number of tiles for each dimension
      - **`ranges`**: Array of ranges for each dimension
    - **`actionsKey`**: Set of action encoder parameter (3 dimensions: see actors)
      - ... See stateKey encode types
  - **`session`**: Set of session parameters
    - **`numSteps`**: Number of steps
    - **`seed`**: Random generator seed
    - **`kpisOnPlanning`**: true to dump kpi on planning
    - **`modelFile`**: path of agent model

Example:

```yaml
---
version: "6"
env:
  dt: 0.25
  g: 1.6
  fuel: 244
  initialLocationRange:
    - [-100, 100]
    - [-100, 100]
    - [80, 100]
  spaceRanges:
    - [-500, 500]
    - [-500, 500]
    - [0, 150]
  landingRadius: 10
  landingSpeedLimits: [2, -4]
  optimalSpeedRanges:
   - [0, 1]
   - [-2, 0]
  jetAccRange:
    - [-1, 1]
    - [-1, 1]
    - [0, 3.2]
  rewards:
    flying:
      base: -0.55
      direction: 0.45
    landed:
      base: 1
    hCrashedOnPlatform:
      base: -0.2
      hspeed: -0.5
      vspeed: -0.25
    vCrashedOnPlatform:
      base: -0.2
      hspeed: -0.5
      vspeed: -0.25
    landedOutOfPlatform:
      base: -0.219
      distance: -0.0111
    hCrashedOutOfPlatform:
      base: -0.49
      distance: -0.0111
      hspeed: -0.5
      vspeed: -0.25
    vCrashedOutOfPlatform:
      base: -0.49
      distance: -0.0111
      hspeed: -0.5
      vspeed: -0.25
    outOfFuel:
      base: -0.8
      distance: -0.1
      height: -6.67e-3
    outOfRange:
      base: -1
      distance: -0.0943
  actionDimensions: 3
agent:
  type: ActorCritic
  stateEncoder:
    type: Tiles
    ranges:
    - [-3.14, 3.14]
    - [-3.14, 3.14]
    - [0, 64]
    - [0, 16]
    - [0, 8]
    - [-16, 16]
    noTiles: [3, 3, 3, 3, 3, 3]
  avgReward: -0.6
  rewardDecay: 0.999 # tau = -dt / ln 0.999 = 250 s
  valueDecay: 0.99 # tau = -dt / ln 0.999 = 25 s
  rewardRange:
  - [-30, -4]
  network:
#    seed: 1234
    learningRate: 30e-3
    activation: SOFTPLUS
    numHidden:
    - 100
    - 30
    - 30
    shortcuts:
      - [ 1, 4 ]
    updater: Sgd
    maxAbsGradient: 100
    maxAbsParameter: 10e3
    dropOut: 0.8
  actors:
    - type: PolicyActor
      noValues: 8
      range: 
        - [0, 6.09]
      alpha: 300e-3
      prefRange:
        - [-1.15, 1.15]
    - type: PolicyActor
      noValues: 3
      range:
        - [0, 3]
      alpha: 300e-3
      prefRange:
        - [-1.15, 1.15]
    - type: PolicyActor
      noValues: 5
      range:
        - [-6, 6]
      alpha: 300e-3
      prefRange:
        - [-1.15, 1.15]
  planner:
    planningSteps: 2
    threshold: 1e-3
    minModelSize: 300
    maxModelSize: 1000
    stateKey:
      type: Discrete
      noValues: [32, 32, 32, 32, 32, 32]
      ranges:
      - [-3.14, 3.14]
      - [-3.14, 3.14]
      - [0, 64]
      - [0, 16]
      - [0, 8]
      - [-16, 16]
    actionsKey:
      type: Discrete
      noValues: [8, 3, 5]
      ranges:
        - [0, 6.28]
        - [0, 3]
        - [-6, 6]
session:
  numSteps: 30000
#  seed: 1234
  kpisOnPlanning: true
```

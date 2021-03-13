The configuration file is a YAML file that define the simulation session parameter.

## Parameters

```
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
    learningRate: 100e-3
    maxAbsGradients: 100
    maxAbsParameters: 10e3
    dropOut: 0.8
  actors:
    - type: PolicyActor
      noValues: 8
      range: 
        - [0, 6.09]
      alpha: 4e-3
      prefRange:
        - [-2.4, 2.4]
    - type: PolicyActor
      noValues: 3
      range:
        - [0, 3]
      alpha: 2e-3
      prefRange:
        - [-2.4, 2.4]
    - type: PolicyActor
      noValues: 5
      range:
        - [-6, 6]
      alpha: 4e-3
      prefRange:
        - [-2.4, 2.4]
  planner:
    planningSteps: 3
    threshold: 1e-3
    minModelSize: 300
    maxModelSize: 1000
    stateKey:
      type: NormalTiles
      noTiles: [32, 32, 32, 32, 32, 32]
    actionsKey:
      type: Tiles
      noTiles: [8, 3, 5]
      ranges:
        - [0, 6.09]
        - [0, 3]
        - [-6, 6]
session:
  numSteps: 30000
  seed: 1234
  kpisOnPlanning: true
```


- **`version`**: Define the configuration file version
- **`env`**: Environment parameters
  - **`dt`**: Simulation time intrval in seconds
  - **`g`**: Gravity acceleration m/s^2
  - **`fuel`**: Initial fuel level
  - **`initialLocationRange`**: Array of 3 ranges for initial location in meters
  - **`spaceRanges`**: Array of 3 ranges for space limits in meters
  - **`landingRadius`**: Maximun landing distance from platform in meters
  - **`landingSpeedLimits`**: Array of maximum landing speeds (horizontal, vertical) in m/s
  - **`optimalSpeedRanges`**: Array of optimal landing speed reanges (horizontal, vertical) in m/s
  - **`jetAccRange`**: Array of 3 thruster acceleration range (x,y,z)
  - **`rewards`**: Set of reward parameters per status
    - **`landed`**: Set of parameters when landed
      - **`base`**: Base reward
      - **`direction`**: direction factor in 1/rad
      - **`distance`**: = distance factor in 1/m
      - **`height`**: = height factor in 1/m
      - **`hSpeed`**: = horizontal speed factor in s/m
      - **`vSpeed`**: vertical speed factor in s/m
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

  - **`type`**: `()` Type ov environment
  - **`actionConfig`**: `(DiscreteActions)` Action configuration
  - **`zRange`**: 150
  - **`vhRange`**: 24
  - **`vzRange`**: 12
  - **`landedReward`**: 100
  - **`vCrashReward`**: -100
  - **`hCrashReward`**: -10
  - **`outOfPlatformReward`**: -3
  - **`outOfRangeReward`**: -100
  - **`outOfFuelReward`**: -100
  - **`rewardDistanceScale`**: 0
  - **`flyingReward`**: -1
  - **`normalize`**:
    - **`clipMin`**: [-10, -10, -10, -24, -24, -12]
    - **`clipMax`**: [10, 10, 10, 24, 24, 12]
    - **`offset`**: [0, 0, 0, 0, 0, 0]
    - **`max`**: [20, 20, 20, 8, 8, 4]
  - **`agent`**: Agent configuration
    - **`type`**: ActorCritic
    - **`avgReward`**: 0
    - **`rewardDecay`**: 0.99
    - **`valueDecay`**: 0.99
    - **`rewardRange`**: [-100, 100]
    - **`network`**: ANN parameters
      - **`numHiddens`**: array of size of hidden layers
      - **`shortcuts`**: array of shortcuts between layer for residual network
      - **`updater`**: (`Sgd`) Type of updater
      - **`learningRate`**: Learning rate
      - **`maxAbsGradients`**: Maximun gradient value
      - **`maxAbsParameters`**: Maximum weight value
      - **`dropOut`**: Drop out probability
    - **`actors`**: Array of 3 actors parameters each for actuator
      - **`type`**: (`PolicyActor`) Type of actor
        - alpha: the alpha parameter of actor
        - prefRange: range of output
- **`session`**: Session parameters
  - **`numSteps`**: Number of steps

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

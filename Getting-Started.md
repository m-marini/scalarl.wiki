The simulator is written in [Scala language](https://www.scala-lang.org/) and use [DeepLearning4j library](https://deeplearning4j.org/).
The analysis and reports are written in [Octave language](https://www.gnu.org/software/octave/)

### Build

To build the scalarl source, you need [sbt](https://www.scala-sbt.org/) installed.
Run the following command:
```bash
    sbt stage
```

In the `target/universal/stage` folder you will find all the files to run the simulator.

### Run

To run a simulation session you need a configuration file (e.g. `v6/lander11.yaml`) and execute the following command
```bash
    ../target/universal/stage/bin/scalarl --conf=v6/lander11.yaml
```

If kpi file or trace file or dump file are required for analysis add the parameters to the command and execute:
```bash
    ../target/universal/stage/bin/scalarl --conf=lander11.yaml --kpiFile=kpi.csv --traceFile=trace.csv --dumpFile=dump.csv
```

### Generate a single epoch simulation

If you want to analyze the performance of the system you have to generate a lot of simulation sessions

First you have to build the code as in the Build chapter.

At folder v6 you can find the script to run analysis of the performance.
You can run a single epoch by running
```bash
    ./runnit.sh 11 1 1
```
It generates a single epoch session using the `lander-11.yaml` configuration file
It produces a `kpi-11-1.csv` kpi file, a `dump-11-1.csv` dump file.

To analyze the ANN performance open octave and run 
```octave
    analyzeDiscreteAgent(csvread("kpi-11-1.csv"));
```
This will draw the analysis charts and print the analisys results.


### Generate a multiple epochs simulation

To generte a 10 epochs session you can run
```bash
    ./runnit.sh 11 1 10
```

It generates a 10 epochs session using the `lander-11.yaml` configuration file.
It produces a `kpi-11-1.csv` kpi file, a `dump-11-1.csv` dump file containing 10 epochs sequence.
Each epoch starts with a new agent.

The dump data have to be averaged using the octave procedure
```octave
    averageFile("dump-11-1.csv", "dump-11.csv");
```

### Generate a concurrent multiple epochs simulation

To generte 4 concurrent sessions each with 10 epochs you can run 4 processes
```bash
    ./runnit.sh 11 1 10&
    ./runnit.sh 11 2 10&
    ./runnit.sh 11 3 10&
    ./runnit.sh 11 4 10&
```

This produces 4 kpi files:
- `kpi-11-1.csv`
- `kpi-11-2.csv`
- `kpi-11-3.csv`
- `kpi-11-4.csv`

and 4 dump files:
- `dump-11-1.csv`
- `dump-11-2.csv`
- `dump-11-3.csv`
- `dump-11-4.csv`

each containing 10 epochs sequence.

### Running different configuration

You may use different configuration file to run the simulation

Currently there are 4 configurations available:

* `lander-111.yaml`: Discrete agent without planning, compressed rewards, continuos status encoder
* `lander-112.yaml`: Discrete agent with prioritized swapping plannin, compressed rewards, continuos status encoder
* `lander-121.yaml`: Discrete agent without planning, compressed rewards, tiles status encoder
* `lander-122.yaml`: Discrete agent with prioritized swapping plannin, compressed rewards, tiles status encoder

E.g.
To run a simulation session with `lander21.yaml` configuration file, execute the following command
```bash
    ./runnit.sh 21 1 1
```

### Scaling parameters

When optimizing the learning of the agent the tecnic of empirical scaling some parameters can be applied.

The parameter can be incremented or decremented to some fix factor, usually the value are ` ..., 0.1, 0.3, 1, 3, 10, 30, ... `.

The approximates limits to the next or previous values are

- 1.7e(n) <= x < 5.48e(n), x = 3e(n)
- 5.48e(n) <= x < 1.7e(n+1),  x = 1e(n+1)

### Command line options

- `--conf=<filename>`: set the filename of configuration
- `--epoch=<n>`: set the epoch number
- `--kpiFile=<filename>`: set the filename of kpi
- `--dumpFile=<filename>`: set the filename of dump
- `--traceFile=<filename>`: set the filename of trace

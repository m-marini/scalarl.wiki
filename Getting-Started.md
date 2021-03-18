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

To run a simulation session you need a configuration file (e.g. `v5/lander11.yaml`) and execute the following command
```bash
    ../target/universal/stage/bin/scalarl --conf=v5/lander11.yaml
```

If kpi file or trace file or dump file are required for analysis add the parameters to the command and execute:
```bash
    ../target/universal/stage/bin/scalarl --conf=lander11.yaml --kpiFile=kpi.csv --traceFile=trace.csv --dumpFile=dump.csv
```

### Generate a single epoch simulation

If you want to analyze the performance of the system you have to generate a lot of simulation sessions

First you have to build the code as in the Build chapter.

At folder v5 you can find the script to run analysis of the performance.
You can run a single epoch by running
```bash
    ./runnit.sh 11 1 1
```
This generates a single epoch session using the lander-11.yaml configuration file and produces a kpi-11-1.csv file

To analyze the performance open octave and run 
```octave
    analyzeDiscreteAgent(csvread("kpi-11-1.csv"));
```
This will draw the analysis charts and print the analisys results.

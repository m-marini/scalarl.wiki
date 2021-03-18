The simulator is written in [Scala language](https://www.scala-lang.org/) and use [DeepLearning4j library](https://deeplearning4j.org/).
The analysis and reports are written in [Octave language](https://www.gnu.org/software/octave/)

### Build

To build the scalarl source, you need [sbt](https://www.scala-sbt.org/) installed.
Issue the following command:
```bash
    sbt stage
```

In the `target/universal/stage` folder you will find all the files to run the simulator.

### Run

To run a session simulation you need a configuration file (e.g. `v5/lander11.yaml`) and execute the following command
```bash
    ../target/universal/stage/bin/scalarl --conf=v5/lander11.yaml
```

If kpi file or trace file or dump file are required for analysis add the parameters to the command and execute:
```bash
    ../target/universal/stage/bin/scalarl --conf=lander11.yaml --kpiFile=kpi.csv --traceFile=trace.csv --dumpFile=dump.csv
```

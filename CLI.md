# Command Line Interface

The `fex.py` file is a central point of managing benchmarks. It has three main commands:

* **install** - installs a benchmark/compiler by name

```sh
./fex.py install -n foo
```

Under the hood it looks at all installation scripts in the `install` directory and runs the first one that matches the name `foo.sh`.

* **run** - runs an experiment

```sh
./fex.py run -n foo_bar --num_threads N --num_runs M --type baz
```

This command runs the experiment named *foo_bar* (located in `experiments/exp_foo_bar`) M times and using, if possible, N threads.
Build constants (and any other parameters) are defined in Makefile `experiments/makefiles/Makefile.baz`.

* **collect** - collect statistics based on received results

```sh
./fex.py collect -n foo_bar --stats perf
```

* **plot** - build plot based on received results (**under construction**)

```sh
./fex.py plot -n foo_bar -t memory
```

## Run arguments

Full CLI of **run** command:

* `--names, -n`: Names of experiments to run
* `--num_runs`: How much times to run the experiments (results will be averaged on the collection stage)
* `--num_threads`: Maximum number of threads (multiple values possible)
* `--types, -t`: Build type (multiple values possible). E.g `-t gcc_native icc_native`
* `--stats`: Statistics tool used for measurement like perf-stat, time, etc
* `--partial_experiment`: Perform an experiment partially: `--partial_experiment build` - only build benchmarks, `--partial_experiment run` - only run them
* `--benchmark_name, -b`: Run only one benchmark from the benchmark suite
* Debug mode (`./entrypoint.py -d run ...`): shows much more information about build and execution,
and may set some helpful environmental variables.

For the most up-to-date information run:

```sh
./entrypoint.py --help
```
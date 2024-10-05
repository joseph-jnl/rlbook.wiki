Run bandit with sweeps over n_cpu's. Note the `-m` flag to enable sweeping:  
`python run.py -m experiment.upload=true experiment.tag=cpu_profile run.steps=1000 run.n_runs=2000 run.n_jobs=1,2,3,4,5,6,7,8`



***

Run [austin](https://github.com/P403n1x87/austin) profiler on multiprocessing child procs with output piped to [flamegraph](https://github.com/brendangregg/FlameGraph). Note the `-C` flag to enable profiling child processes: 

`austin -C -i 1ms python run.py run.steps=1000 run.n_runs=20 | sed '/^#/d' | ~/projects/FlameGraph/flamegraph.pl --countname=μs > test.svg`


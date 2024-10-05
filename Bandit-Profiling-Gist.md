
Run [austin](https://github.com/P403n1x87/austin) profiler on multiprocessing child procs with output piped to [flamegraph](https://github.com/brendangregg/FlameGraph): 

`austin -C -i 1ms python run.py run.steps=1000 run.n_runs=20 | sed '/^#/d' | ~/projects/FlameGraph/flamegraph.pl --countname=μs > test.svg`
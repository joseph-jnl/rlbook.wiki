Run bandit with sweeps over n_cpu's. Note the `-m` flag to enable sweeping:  
`python run.py -m experiment.upload=true experiment.tag=cpu_profile run.steps=1000 run.n_runs=2000 run.n_jobs=1,2,3,4,5,6,7,8`

<img width="1318" alt="image" src="https://github.com/user-attachments/assets/caf5cb0d-3ccc-488e-8c7b-08ad04de4daf">


***

Run [austin](https://github.com/P403n1x87/austin) profiler on multiprocessing child procs with output piped to [flamegraph](https://github.com/brendangregg/FlameGraph). Note the `-C` flag to enable profiling child processes: 

`austin -C -i 1ms python run.py run.steps=1000 run.n_runs=20 | sed '/^#/d' | ~/projects/FlameGraph/flamegraph.pl --countname=μs > test.svg`

<img width="1185" alt="image" src="https://github.com/user-attachments/assets/63c57847-0d50-4491-8f88-c63e9a4dbce1">



<img width="1185" alt="image" src="https://github.com/user-attachments/assets/2a67d862-41f3-4388-9533-8d4238941ebc">

<img width="1185" alt="image" src="https://github.com/user-attachments/assets/5550980b-814e-45f8-bb9e-085a0888cd35">

***


[Instantiating objects with Hydra](https://hydra.cc/docs/1.1/advanced/instantiate_objects/overview/#internaldocs-banner)

> By default, the parameters passed to the target are either primitives (int, float, bool etc) or OmegaConf containers (DictConfig, ListConfig). OmegaConf containers have many advantages over primitive dicts and lists, including convenient attribute access for keys, [duck-typing as instances of dataclasses or attrs classes](https://omegaconf.readthedocs.io/en/latest/structured_config.html), and support for [variable interpolation](https://omegaconf.readthedocs.io/en/latest/usage.html#variable-interpolation) and [custom resolvers](https://omegaconf.readthedocs.io/en/latest/custom_resolvers.html). If the callable targeted by instantiate leverages OmegaConf's features, it will make sense to pass DictConfig and ListConfig instances directly to that callable.

> That being said, in many cases it's desired to pass normal Python dicts and lists, rather than DictConfig or ListConfig instances, as arguments to your callable. You can change instantiate's argument conversion strategy using the _convert_ parameter. Supported values are:

>     "none" : Default behavior, Use OmegaConf containers
>     "partial" : Convert OmegaConf containers to dict and list, except Structured Configs.
>     "all" : Convert everything to primitive containers

<img width="509" alt="image" src="https://github.com/user-attachments/assets/8778a68f-82a8-4459-bb6d-78c2c4107467">

<img width="1318" alt="image" src="https://github.com/user-attachments/assets/df608a06-1c4c-47b6-b9d9-d72f93f765a2">

<img width="1177" alt="image" src="https://github.com/user-attachments/assets/8629f6c8-f308-4cdb-8f5d-535d6cb6f558">

<img width="1177" alt="image" src="https://github.com/user-attachments/assets/96eef3bf-a8a1-467e-96d3-76b2f27b8c25">



***
<img width="1315" alt="image" src="https://github.com/user-attachments/assets/aec20150-6241-43e1-afce-551f04935052">


<img width="1169" alt="image" src="https://github.com/user-attachments/assets/c63eba7b-88bb-465e-9dd3-16fe3b487b3f">

[fstrings in debug logging statements are not lazy.](https://google.github.io/styleguide/pyguide.html#3101-logging)

<img width="563" alt="image" src="https://github.com/user-attachments/assets/6ce4f82a-7163-4a3d-a7f4-2742bf278374">

***

<img width="1315" alt="image" src="https://github.com/user-attachments/assets/9d3926db-64f1-4717-ba68-cce436a9cc8c">

<img width="1191" alt="image" src="https://github.com/user-attachments/assets/a9eb5ff6-b7de-46b1-841f-328c9deaeb26">

![image](https://github.com/user-attachments/assets/06bebc4d-49c1-4a3a-be34-3b5caf340d01)

***

<img width="490" alt="image" src="https://github.com/user-attachments/assets/c1738019-6551-482f-aa0c-adfc2b5dcb70">


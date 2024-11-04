A quick screen grab of the wandb dashboard for the sweep below (where `n_jobs` parameterized the number of parallel processes to spin up):   
\`\`\`bash  
`python run.py -m experiment.upload=true experiment.tag=cpu_profile run.steps=1000 run.n_runs=2000 run.n_jobs=1,2,3,4,5,6,7,8`  
\`\`\` 

![](https://github.com/user-attachments/assets/caf5cb0d-3ccc-488e-8c7b-08ad04de4daf)

and we can immediately observe:

1. Scaling from one to two processes nearly halves our original run time\!  
2. We quickly hit diminishing returns for each additional process, until there's really no further incremental gains at all.

Let's run NetProphet 2.0 in parallel processing mode on your HPC cluster. Execute this in command line (with the option to receiving email notifications for success/failure):

```
$ cd ${NETPROPHET2_DIR}
$ sbatch [--mail-type=END,FAIL --mail-user=<your_email>] NetProphet2 -f <config_file>
```

Once executed, a job has been submitted to the SLURM manager. You will see following messages that monitor the progress in `LOG/NetProphet2_masterlog_*`:

```
Unlocking working directory.
Provided cores: 2
Rules claiming more threads will be scaled down.
Job counts:
	count	jobs
	1	all
	1	assemble_final_network
	1	build_motif_network
	1	combine_npwa_bnwa
	1	infer_motifs
	1	make_directories
	1	map_bart_network
	1	map_np_network
	1	prepare_resources
	1	score_motifs
	1	weighted_average_bart_network
	1	weighted_average_np_network
	12
rule make_directories:
	output : ...
1 of 12 steps (8%) done
rule prepare_resources:
...
2 of 12 steps (17%) done
...
...
...
12 of 12 steps (100%) done
```
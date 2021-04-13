The results of the evolutionary process should be inspected in order to gain some insights on the final solutions. For this purpose, a set of dedicated scripts, which perform data collection and charts generation, is provided.

## Locomotion
The locomotion runs automatically provide in the corresponding results folder some charts related to the distribution of fitness, number of selected modules and stiffness in the final population.
Here are illustrated the available visualization scripts, which can be found in the `ea_sim/visualization/` folder.

#### `fitness_evolution.py`
This script is used to create a simulations-fitness diagram that displays the average, minimum and maximum fitness value over time (in # of simulations) for a particular run of an evolutionary algorithm.

    python fitness_evolution.py <results-folder> <evo-file>.json

#### `data_plotter.py`
It is employed to compute a comparison chart that summarizes in a single simulation-fitness diagram all the runs of the experiments passed as input. For example:

    python data_plotter.py <mu+lambda_selected_results_folder> <vie_selected_results_folder> <map-elites_selected_results_folder> --out-file <out-path>.pdf --max-fit <desired-fit-val> --labels "mu+lambda" "ViE" "MAP-elites" --sims-budget <number-of-total-simulations>

allows the creation of a comparison chart among the three different algorithms. The generated diagrams are stored in the folder containing the first experiment directory, under the folder `evo_plots`. Note that when parameter `--sims-budget` is set, the data of experiments that have not evolved till that limit are extended to allow a fair comparison.

An example for comparing the same experiment at different stiffness levels is:

    python `data_plotter.py` <mu+lambda_selected_results_folder> <mu+lambda_low_results_folder> <mu+lambda_high_results_folder> --out-file <out-path>.pdf --max-fit <desired-fit-val> --labels sel low high

#### `map_like.py`
This script is used for generating a MAP-Elites like visualization of chosen feature space for the non-illumination algorithm. It exploits generated history to produce such a map.

    python map_like.py <experiment-result-folder> <history-file>.csv --max-fit

In any case, running the scripts with the `-h` flag is possible to obtain a brief description of their input parameters.

#### MAP-Elites
One of the peculiar features of the MAP-Elites algorithm is the fact that the archive changes across the time. Due to the changing behavior, it may be possible that observing archive evolution could yield some interesting information that might be missed analyzing only the last version of it. For this reason the script `map_evolution.py`, located under the usual folder `ea_sim/visualization`, which builds an animation of the evolution of the archive based on the data saved at each generation.

    python map_evolution.py <experiment-result-folder> <history-file>.csv --max-fit --single --noisy

#### Robot Trajectories
The script `visualize_trajectory.py` permit the generation of a trajectory plot, that depicts the path that a robot produce travelling on the ground for 20 seconds, either from a single file or a folder containing multiple trajectory descriptions. These trajectory description are generated during the final stage of the evolutionary process, during data saving. For example:

    python visualize_trajectory.py --input-folder <trajectory-result-folder> --output-file <trj>.pdf --show-actuators

**`archives_comparison.py`** and **`trajectories_comparison.py`** are two script that plot in rows the MAPs and trajectories of each runs of an experiment.

**`map_merging.py`** is a script for combining together multiple archives or history file in a single one and plot the visualization of the merged one (use `-h` flag to see which are the available arguments).

## Goal reaching/Squeezing
A script is provided to plot in an easy way many significant diagrams for an experiment run: `ea_sim/analyze_results_adv_tasks.py`. It takes as input the results directory and the execution type, providing as output several charts; look at the help message (`-h`) for additional details on the parameters. Specifically, the `analyze_results_adv_tasks.py` script exploits several scripts located inside the `ea_sim/visualization_adv_task` folder (plus the `fitness_evolution.py` script taken from the `ea_sim/visualization` directory). This folder contains also scripts to perform comparison analyses on different algorithms with multiple runs for each of them.

#### Comparison analyses scripts
The first step to perform comparison analyses consists in merging the result directories of the runs. In order to do this, the script `merge_runs.py` is provided. This script expects the result folders related to the same experiment to have the same name plus a suffix in the form `_<run_number>` (each of these folders should contain the results of a single evolutionary seed). For an example of the expected structure, look at the `"results_dir"` parameter inside the `.json` configuration files of the experiments contained in `ea_sim/cluster_exps`. After the execution of this script, it is possible to run several scripts contained in `ea_sim/visualization_adv_task` on the resulting folders: 
* `archives_comparison.py`, to produce a comparison heatmap representation for the different runs of an algorithm (MAP-like algorithms)
* `data_plotter.py`, to generate fitness trend comparison plots
* `elapsed_time_comparison.py`, to produce boxplots of execution times
* `plot_multi_hof_morph_stats.py` and `plot_multi_hof_controllers_stats.py`, to produce various charts related to the Halls of Fame, such as the distribution of fitness, number of modules, stiffness, controller edges etc. across runs for each algorithm (cannot be used for controller evolution)
* `plot_best_controllers_stats_contr_evo.py`, to generate boxplots of connection usage ratio per edge type (controller evolution only)
* `plot_multi_species.py`, to produce comparison speciation charts (only for controller evolution and co-evolution experiments)

All these scripts expect the input files to be named as the ones produced by `merge_runs.py`, hence with a suffix representing the run number.

#### Other scripts
Other interesting scripts (working on the original result folders, not for comparison) are:
* `convert_history_to_archive.py`, which generates a morphology-related archive starting from the history of the evolution (devised for co-evolution experiments, in order to generate heatmap representations also for them)
* `generate_heatmaps.py`, which allows for heatmaps generation (double archives, single archives, also single to double archives)
* `merge_double_archives.py`, which performs the simulation of the individuals contained in the morphology-related archive in order to produce a single archive starting from the double one.

**Note**: all the scripts contained in `ea_sim/visualization_adv_task` support the `-h` flag, to show the available/expected parameters and their meaning.
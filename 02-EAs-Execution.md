All the files related to the evolutionary algorithms are located inside the `ea_sim` folder. In detail, the folder in question contains: the `main` scripts; the implementation of the evolutionary algorithms; the configuration files of the experiments; the visualization and the statistics scripts; some benchmarks.

The whole evolutionary framework is implemented in Python 3. In order to evaluate the fitness of the tensegrity soft modular robots evolved, the framework exploits sub-processes, which execute the simulation applications (based on NTRT) that are located in the `simulation` folder.

## Locomotion Experiments
To start a locomotion evolutionary experiment, it is sufficient to go inside the `ea_sim` directory, choose which experiment to run from the `experiments` (global stiffness) or `exps_per_mod_stiff` (multi-stiffness) folders and run the following command:

    python main.py <exp_file_setting.json>

The results of the simulation will be saved in the `result_dir` folder specified in `<exp_file_settings.json>`. In case it is necessary to change output directory, please edit the `<exp_file_settings.json>` configuration file.

##### Batch Execution
It is also possible to automatically carry out all the default locomotion experiments located in the `ea_sim/experiments` folder by means of the `exp_launcher.sh` script. This script runs one experiment at a time using the configuration located in the `ea_sim/experiments` folder, collects the results and provides some charts.

##### Multi-Stiffness Experiments
As concerns the multi-stiffness experiments, their configuration files can be found inside the `ea_sim/exps_per_mod_stiff` folder; the `exp_per_mod_stiff_launcher.sh` script is offered for automatizing the runs.

**Note:** these commands have been used for the execution of the evolutionary process within the Docker container. However, these same command should work also inside a local environment.

## Goal reaching experiments
To start a goal reaching experiment, it is sufficient to choose an experiment from the `experiments_gr` folder and execute the corresponding main file (from the `ea_sim` directory).

For controller evolution:

    python main_contr_evo.py <path_to_json_conf_file> <path_to_txt_NEAT_conf_file>

For co-evolution:

    python main_coev.py <path_to_json_conf_file> <path_to_txt_NEAT_conf_file>

For Double Map MAP-Elites:

    python main_double_map.py <path_to_json_conf_file> <path_to_txt_NEAT_conf_file>

For MAP-Elites (single map):

    python main_single_map.py <path_to_json_conf_file> <path_to_txt_NEAT_conf_file>


The results will be stored in the `result_dir` folder specified in `<json_conf_file>`.

## Squeezing experiments
For squeezing experiments, the procedure is the same as the one described for goal reaching. The only difference lies in the location of the configuration files, which can be found inside the `experiments_sgr` folder. Actually, configuration files for controller evolution are not provided for squeezing.

## Checkpoints
During the execution of an experiment, the status of the process is periodically saved (according to the specified frequency). To restart the execution from a checkpoint, it is sufficient to append the `--use-checkpoint` flag at the end of the execution command.

## Experiments Configuration
The parameters of the experiments are specified in the `json` (and `txt`, if not locomotion) file(s). Starting from those files, it is also possible to customize the experiment runs (simulation, EA parameters...).


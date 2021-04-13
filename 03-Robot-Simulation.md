## Locomotion and Measurements
The robot simulation application is provided under different modes:

 + *Background simulation* → employed in the evolutionary process to obtain the fitness value of the selected robot configuration
 + *Behavior visualization* → used to get insights in developed locomotion strategies
 + *Static measurements* → allows for understanding how modules are built from the simulator and measuring cables length
 + *Robot measurements* → used to evolve the Ks parameters adopted in the NN controller formula
 + *CoM measurements* → exploited to compute where the centres of mass of the rods of a single module are located, throughout the simulation duration

In particular, the first one allows the evolutionary algorithms to assess the fitness of a solution by letting the robot move within a certain time span and measuring how far it has moved from the initial point. On the contrary, the second one is meant for visualization purposes, hence it runs without time limits and provides an environment to display and interact with the simulation. The other ones are employed for measurements and can be extended depending on the needs.

#### Execution Examples
 + Background simulation:

       /home/tensoft/simulation/apps/robotSimulation <noise_type> <noise_level> <sim-seed> <init_position> <robot-configuration-string>

 + Behaviour visualization:

       /home/tensoft/simulation/apps/robotVisualization file ../results/<experiment>/best/<robot_file.txt> <noise_type> <noise_level> <sim-seed>

    **Note:** to close the visual simulation press <kbd>q</kbd>. Moreover, if neither the noise nor the seed parameter are provided, no noise is applied to the simulation and the `sim-seed` is set to 42.
 
 + Static measurements:

       /home/tensoft/simulation/apps/robotStatic file <robot_file.txt>

 + Robot measurements:

       /home/tensoft/simulation/apps/robotMeasurements file ../results/<experiment>/best/<robot_file.txt> <noise_type> <noise_level> <sim-seed>

 + CoM measurements:

       /home/tensoft/simulation/apps/robotCOM file ../results/<experiment>/best/<robot_file.txt>

    **Note:** no noise is applied during the measurements.

## Goal reaching
Goal reaching simulations require the direction of movement of the morphology as input parameter, in order to identify the head module. This information is provided by the `robotDirection` executable:

       /home/tensoft/simulation/apps/robotDirection <noise_type> <noise_level> <sim_seed> <robot_configuration_string>

**Note**: the `<noise_type>` is usually set to 1 (Gaussian noise) and the `<noise_level>` to 0.035. The `<robot_configuration_string>` is in the form `0 <module_order> - <chile_module> - <connection_face> - <frequency> - <amplitude> - <phase> - <rotation> - <stiffness> -- <module order> ...` (0 represents the initial position)

To perform a goal reaching simulation, the command is the following:

      /home/tensoft/simulation/apps/robotSimulationGR <sim_time> <noise_type> <noise_level> <sim_seed> <path_to_controller_txt_file> <movement_direction> <target_distance> <target_bearing> <robot_configuration_string>

**Note**: the controller file structure is defined by the EA Python code; run a test experiment (config files in `ea_sim/test_exps_gr`) to see the structure. The `<target_bearing>` unit of measure is rad.

#### Logging
Another executable is provided for logging purposes, i.e., `robotSimulationGRLog`. It takes as input an additional parameter between the target bearing and the configuration string, i.e., the name of the log file, which will be used to store information about the simulation (the file is saved inside the `simulation/nn_data` folder). This executable is used by the "MAP" EAs.

#### Visualization
To visualize a goal reaching simulation, the command is the following:

      /home/tensoft/simulation/apps/robotVisualizationGR in <noise_type> <noise_level> <sim_seed> <path_to_controller_txt_file> <movement_direction> <x_target_coordinate> <z_target_coordinate> <robot_configuration_string>

## Squeezing
Squeezing simulations require also the rotation angle (in rad), in addition to the movement direction, as input parameter. This value is used to rotate the morphology so that at the beginning it faces perpendicularly the north wall. The angle is provided by the `robotRotationAngle` executable:

       /home/tensoft/simulation/apps/robotRotationAngle <movement_direction> <robot_configuration_string>

To run a squeezing simulation, the command is the following:

      /home/tensoft/simulation/apps/robotSimulationSGR <sim_time> <noise_type> <noise_level> <sim_seed> <path_to_controller_txt_file> <movement_direction> <rotation_angle> <target_distance> <target_bearing> <robot_configuration_string>

#### Logging
As for goal reaching, also for squeezing, an additional executable is provided for logging purposes, i.e., `robotSimulationSGRLog`. It takes as input an additional parameter between the target bearing and the configuration string, i.e., the name of the log file, which will be used to store information about the simulation (the file is saved inside the `simulation/nn_data` folder). This executable is used by the "MAP" EAs.

#### Visualization
To visualize a squeezing simulation, the command is the following:

      /home/tensoft/simulation/apps/robotVisualizationSGR in <noise_type> <noise_level> <sim_seed> <path_to_controller_txt_file> <movement_direction> <rotation_angle> <x_target_coordinate> <z_target_coordinate> <x_head_module_initial_coordinate> <z_head_module_initial_coordinate> <number_of_modules> <target_bearing> <robot_configuration_string>

## Simulation/Visualization of solution discovered during the evolution
To simplify the simulation/visualization of a solution discovered by an EA, a script is provided: `ea_sim/coevolution/exec_coev_sim.py`. This script can be used for co-evolution, Double Map MAP-Elites, and MAP-Elites (single map) experiments, but not for controller evolution ones. Use the help flag (`-h`) to understand its usage.
# ECE 401 Project
This is the repository for my ECE 401 final project. It contains the required source code, and files necessary to recreate the results from my project implementing a victim cache in gem5.

## gem5 simulator
The steps for compiling the baseline gem5 simulator can be found at https://www.gem5.org/getting_started/. 

For my project the simulator was compiled using only the RISC-V ISA on a 64-bit system, so it is recommended that those are the same when compiling. 

## Code changes
Once compiled a gem5 folder will be created on your computer. This repository provides all of the necessary files to reproduce my results from the project. The following steps will show you exactly where each file goes. 

### Configuration files
Download the folder [Project_Configs](Project_Configs). This file contains all of the configuration files for running the two workloads. There is a "baseline" and "custom" configuration for each of the workloads. The "baseline" configuration is the baseline, and the "custom" configuration is the one with the added victim cache.

Once you download the folder, copy it to gem5/configs/ in your gem5 folder.

### Workloads
Download both [workload_1](workload_1) and [workload_2](workload_2). These files are the actual executables for each workload. The configuration files will automatically run them when built, they just need to be copied into your gem5 build first. Copy them both to the root of your gem5 folder.

### Cache source files
The final download is the modified source files. These files are in [cache.zip](cache.zip). Download this folder and unzip it. Navigate to the gem5 folder gem5/src/mem/cache/. Here you want to replace the entire folder with the one downloaded from the repository.

Once you've replaced the cache folder in your gem5 build, you now can go ahead and rebuild it. You can rebuild it using:

'scons build/RISCV/gem5.opt -j4'

## Running simulations
After rebuilding gem5 with the source code changes you can now run each workload for both the baseline and custom configurations. To do this run the command:

'./build/RISCV/gem5.opt configs/Project_Configs/<chosen configuration\workload>' 

Just replace <chosen configuration\workload> with the desired configuration, i.e. 'baseline_workload_1.py'.

This will run the given configuration for that workload, upon a successful run it should have an exit code of 0. It will also create a file called stats.txt, which can be found in gem5/m5out/, which has data and statistics about the processor when running the workload.



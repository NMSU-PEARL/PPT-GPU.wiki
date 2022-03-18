## High-level steps for modeling a GPU workload/application:
 
1. Extract and collect the traces of the application you want to model 
   * This step needs a real Nvidia GPU (with a compute SM capability >= 3.5)
   * build the application using nvcc (_for SASS_) or clang (_for PTX_)
   * run the application through the [_**tracing_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/tracing_tool) and/or the [_**llvm_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/llvm_tool)
   * Traces will be in 3 folders: _**sass_traces**_, _**ptx_traces**_, and _**memory_traces**_

2. Run PPT-GPU on the collected traces
   * build the [_**reuse_distance_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/reuse_distance_tool)
   * choosing a GPU HWto model, or add new configs inside the (hardware)[https://github.com/NMSU-PEARL/PPT-GPU/tree/main/hardware] directory
   * run PPT-GPU with the appropriate knobs 
   * performance results (per kernel) are written in the application parent directory.


## Steps of running:

### (A) Not Using Docker

Assuming you have all the SW & HW (dependencies)[https://github.com/NMSU-PEARL/PPT-GPU/wiki/SW-&-HW-Dependencies] installed

1. **Configure & Update MPI path**   
    * In *simian.py*, update ***defaultMpichLibName*** with the libmpich.so
   
2. **Extract the traces of the application**
    * Go to ***tracing_tool*** folder and follow the instructions in the Readme file to build the tracing tool files
    * For example, to get the traces for a certain application you have to call the tracer.so file that was built from the ***tracing_tool*** before running the application:   
     
      ```
      LD_PRELOAD=~/PPT-GPU/tracing_tool/tracer.so ./app.out
      ```
    
    * You can also extract the PTX traces using the ***llvm_tool*** for the PTX option.
    
      * Go to ***llvm_tool*** folder follow the instructions in the Readme file to build the llvm_tool 
      * (1) you need to recompile the application using llvm and clang++ compiler option, (2) execute and run the application normally 
      * There will be a ***PTX_traces*** directory that has per kernel ".ptx" traces just like the ***sass_traces***
  
 
3. **Build the Reuse Distance tool**

   * Navigate to the [_**reuse_distance_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/reuse_distance_tool) and follow the instructions in the Readme file to build the tool

4. **Modeling the correct GPU configurations**  

   The (hardware)[https://github.com/NMSU-PEARL/PPT-GPU/tree/main/hardware] directory has examples of multiple hardware configurations. You can choose to model one of these or define your own in a new file. You can also define the ISA latencies numbers, and the compute capability configurations inside [_**hardware/ISA**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/hardware/ISA ) and [_**hardware/compute_capability**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/hardware/compute_capability), respectively 

5. **Running the simulations**   

  * Navigate to the home PPT-GPU directory
  
    For example, running a 2mm application on TITAN V with sass traces. Assuming that 2mm path is *"/home/test/Workloads/2mm"*
    ```
    mpiexec -n 2 python ppt.py --app /home/test/Workloads/2mm/ --sass --config TITANV --granularity 2 
    ```
    
    To choose specific kernels only, (let's say in PTX traces): 

    ```
    mpiexec -n 1 python ppt.py --app /home/test/Workloads/2mm/ --ptx --config TITANV --granularity 2 --kernel 1
    ```
    
    **Kernels are ordered in the *app_config.py* file. Please refer to the file to know the information of kernels and the orders**   
  



### (B) Using Docker
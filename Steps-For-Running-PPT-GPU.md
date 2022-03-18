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

### (A) Using your Linux OS (not using Docker)

Assuming you have all the SW & HW (dependencies)[https://github.com/NMSU-PEARL/PPT-GPU/wiki/SW-&-HW-Dependencies] installed

1. **Configure & Update MPI path**   
    * Update _**defaultMpichLibName**_ with the correct libmpich.so path in the [simian.py](https://github.com/NMSU-PEARL/PPT-GPU/blob/main/simian.py) file
   
2. **Extract the traces of the application**   

    a. _SASS/memory traces:_
    * Navigate to [_**tracing_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/tracing_tool) directory and follow the instructions in the Readme file to build the tool
    * To get the traces for a certain application you have preload the **tracer.so** file as a shared library while running the application:   
     
      ```
      LD_PRELOAD=~/PPT-GPU/tracing_tool/tracer.so ./app.out
      ```
    
    b. _PTX traces:_
    
      *  Navigate to [_**llvm_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/llvm_tool) directory and follow the instructions in the Readme file to build the tool 
      * (1) you need to recompile the application using llvm and clang++ compiler option, (2) execute and run the application normally as you are executing it on the GPU HW 
 
3. **Build the Reuse Distance tool**

   * Navigate to the [_**reuse_distance_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/reuse_distance_tool) and follow the instructions in the Readme file to build the tool

4. **Model the correct GPU configurations**  

   The (hardware)[https://github.com/NMSU-PEARL/PPT-GPU/tree/main/hardware] directory has examples of multiple hardware configurations. You can choose to model one of these or define your own in a new file. You can also define the ISA latencies numbers, and the compute capability configurations inside [_**hardware/ISA**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/hardware/ISA ) and [_**hardware/compute_capability**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/hardware/compute_capability), respectively 

5. **Run the simulations**   

  * Navigate to PPT-GPU home directory
  
    For example, running a 2mm application on TITAN V with sass traces. Assuming that 2mm path is *"/home/test/Workloads/2mm"*
    ```
    mpiexec -n 2 python ppt.py --app /home/test/Workloads/2mm/ --sass --config TITANV --granularity 2 
    ```
    
    To choose specific kernels only, (let's say in PTX traces): 

    ```
    mpiexec -n 1 python ppt.py --app /home/test/Workloads/2mm/ --ptx --config TITANV --granularity 2 --kernel 1
    ```
    
    **Kernels are ordered in the *app_config.py* file. Please refer to the file to know the information of kernels and the orders**   
  

<br />

### (B) Using our pre-configured [Docker Images](https://github.com/NMSU-PEARL/PPT-GPU/wiki/Docker-Images-and-Usage)

1. **Extract the traces of the application**
    
    See to [Docker-Images-and-Usage#trace-extraction](https://github.com/NMSU-PEARL/PPT-GPU/wiki/Docker-Images-and-Usage#trace-extraction) and follow the instructions there

2. **Build the Reuse Distance tool**

   * Navigate to the [_**reuse_distance_tool**_](https://github.com/NMSU-PEARL/PPT-GPU/tree/main/reuse_distance_tool)
     ```
     cd PPT-GPU/reuse_distance_tool
     ```
   * build the tool with docker:
      ```
      UUID=$(id -u) GID=$(id -g); docker run --user $UUID:$GID --rm -v $(pwd):$(pwd) -w $(pwd) yarafa/ppt-gpu:simulation-latest make clean && make
      ``` 
3. **Run the simulations**
    
     See [Docker-Images-and-Usage#simulations](https://github.com/NMSU-PEARL/PPT-GPU/wiki/Docker-Images-and-Usage#simulations) and follow the instructions there
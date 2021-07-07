_This page is meant for people who are more familiar with MATLAB than with bash scripts. With a proper bash script, you can run multiple instances of Chem1d easily. But if you feel more comfortable with the MATLAB environment, this page can help you start with your own script_

The instruction tells you how to evoke multiple instances of Chem1d in MATLAB. The following example uses 4 cores. It is suggested to use a number of cores no larger than your actual physical cores. Using more cores than your physical cores triggers hyperthreading, which might not only slow down the overall performance but cause insufficient memory issues. 

```matlab
numCores = 4; 
parpool(numCores);
chem1dCommand = 'path/to/chem1d'; 
spmd 
    workingDir = ['path/to/your/working/directory/processor',num2str(labindex)]
    cd(workingDir)
    [~,~] = system(chem1dCommand) 
end  
```

`chem1dCommand` specifies the path to your chem1d binary. WSL users can use `chem1dCommand = 'wsl path/to/chem1d'` to let MATLAB know it should evoke program in wsl. The `spmd` function will execute code in the statement independently on each core (worker). `system` function evokes an external program, in this case, chem1d. In this way, multiple instances of chem1d are running parallelly. Of course, one should create working directories that contain the essential input files and change path accordingly. `workingDir = ['path/to/your/working/directory/processor',num2str(labindex)]` is just an example for naming your directories. Each core has its own labindex (from 1 to N). Since each core has different input settings, the working directories are different as well. 

# Advanced usage
There are some occasions that one might want to evoke chem1d and hope it is running in the background. For instance, in a TIMEINDEPENDENT case, you want chem1d running while at the same time check whether the flame has quenched. If quenched then stop chem1d. 
```matlab
spmd 
    system(['exec -a chem1d_',num2str(labindex),'path/to/chem1d &']);
    while flame_has_not_quenched
        check_flame_status
        if ~flame_has_not_quenched
            system(['pkill -f chem1d_',num2str(labindex)]);
        end
    end
end  
```
`system(['exec -a chem1d_',num2str(labindex),'path/to/chem1d &'])` execute chem1d in the background because of the & symbol. The flag `-a` assigns this job with a tag. Later we will use this tag to terminate chem1d.
In the `while` loop, you can develop an algorithm for detecting whether the flame has quenched. If the flame has quenched, `system(['pkill -f chem1d_',num2str(labindex)])` will terminate chem1d by the tag assigned to the processor. Otherwise, the `while` loop iterates and continuously checking the status of the flame. \
This example shows that you can automatize the chem1d process without humans oversight. Making overnight simulations possible.

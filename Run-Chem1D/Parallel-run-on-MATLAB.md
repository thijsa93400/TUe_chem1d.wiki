_This page is meant for people who are more familiar with MATLAB than with bash scripts_. 

The instruction tells you how to evoke multiple instances of Chem1d in MATLAB. The following example uses 4 cores. It is suggested to use a number of cores no larger than your actual physical cores. Using more cores than your physical cores triggers hyperthreading, which might not only slow down the overall performance but cause insufficient memory issues. 

```
numCores = 4; 
parpool(numCores);
chem1dCommand = 'path/to/chem1d'; 
spmd 
    [~,~] = system(chem1dCommand) 
end  
```

`chem1dCommand` specifies the path to your chem1d binary. WSL users can use `chem1dCommand = 'wsl path/to/chem1d'` to let MATLAB know it should evoke program in wsl. The `spmd` function will execute code in the statement independently on each core (worker). `system` function evokes an external program, in this case, chem1d. In this way, multiple instances of chem1d are running parallelly. Of course, one should create working directories that contain the essential input files and change path accordingly. 

# Advanced usage
There are some occasions that one might want to evoke chem1d and hope it is running in the background. For instance, in a TIMEINDEPENDENT case, you want chem1d running while at the same time check whether the flame has quenched. If quenched then stop chem1d. 
```
spmd 
    system(['exec -a chem1d_',num2str(labindex),'path/to/chem1d &']);
    if flame_has_quenched
        system(['pkill -f chem1d_',num2str(labindex)]);
    end
end  
```
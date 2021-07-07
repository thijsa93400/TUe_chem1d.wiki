_This page is meant for people who are more familiar with MATLAB than with bash scripts_. 

The instruction tells you how to invoke multiple instances of Chem1d in MATLAB. The following example uses 4 cores. It is suggested to use a number of cores no larger than your actual physical cores. Using more cores than your physical cores triggers hyperthreading, which might not only slow down the overall performance but cause insufficient memory issues. 

```
numCores = 4; 
parpool(numCores);
chem1dCommand = 'chem1d'; 
spmd 
    [~,~] = system(chem1dCommand) 
end  
```

`chem1dCommand`
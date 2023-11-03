If you have installed the software suite in the previous steps, you may just start NG-Scope with default parameters in the config file.
```
cd ngscope/src/
```
Then call `ngscope` script with mandatory and optional parameters:
```
./ngscope -c <Config File>         // [Mandatory] NG-Scope configuration file.
./ngscope -s <SIB Output File>     // [Optional] Output file where the decoded SIB messages will be stored.
./ngscope -o <DCI Output Folder>   // [Optional] Output folder where DCI logs will be stored.
./ngscope -h                       // [Optional] Show this menu.
```
Note that the default config file is in `~/NG-Scope/ngscope/config/` folder after installation.
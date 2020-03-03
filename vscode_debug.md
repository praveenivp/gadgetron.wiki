This page introduces you to setting up debugging environment in Visual Studio code. A similar debugger setup using eclipse can be found [here](https://github.com/gadgetron/gadgetron/wiki/Visual-debug-Gadgetron-in-Ubuntu-using-Eclipse).   

## Install and configure vscode 
1. download it from here or get it from the snapstore 
`
Sudo snap install --classic code
`

![**These are the extensions you  need**](https://raw.githubusercontent.com/praveenivp/gadgetron/master/doc/vscode_extensions.png)



## Configure the project

### Building the debug version
make sure the installed gadgetron is debug version
```
cd gadgetron
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ../
make
sudo make install

```
To verify the current build version
`cat CMakeCache.txt | grep  "CMAKE_BUILD_TYPE"  `
### cmake tasks
### settings.json
```
{
    "C_Cpp.default.configurationProvider": "vector-of-bool.cmake-tools",
    "cmake.configureOnOpen": true
}
```

### launch.json

```
{ 
    "version": "0.2.0", 
    "configurations": [ 
        { 
            "name": "(gdb) Attach to process", 
            "type": "cppdbg", 
            "request": "attach", 
            "program": "/usr/local/bin/gadgetron", 
            "processId": "${command:pickProcess}", 
            "MIMode": "gdb", 
            "miDebuggerPath": "/usr/bin/gdb", 
            "targetArchitecture": "x64", 
            "additionalSOLibSearchPath": "/usr/local/lib/**", 
            "setupCommands": [ 
                { 
                    "description": "Enable pretty-printing for gdb", 
                    "text": "-enable-pretty-printing", 
                    "ignoreFailures": false, 
                } 
            ], 
            "logging": {  
                "trace": true,  
                "traceResponse": true 
                }, 
        } 
    ] 
} 
```

### Debugging without root
Usually, the debugger(GDB in this case) needs superuser privileges every time you want to attach it to the gadgetron. This is because of the default kernel's security setting which block a process from spying on an another process. The current setting can be seen through the following command

`cat /proc/sys/kernel/yama/ptrace_scope `

The default ptrace_scope value of 1 blocks one process from examining and modifying another process unless the second process (child) was started by the first process (parent). However, you relax this security feature for easy debugging by setting it to 0 rather than using elevated privileges every time. More info on Ptrace_scope flag [here](https://linux-audit.com/protect-ptrace-processes-kernel-yama-ptrace_scope/).

`echo 0 | sudo tee /proc/sys/kernel/yama/ptrace_scope`

### Add cmake intermediate files to .gitignore list

When builing the project with cmake, lot of intemediaterey files are created. To exclude them from the version control, add those files / extensions to the .gitignore file found in the root gadgetron directory. This is the list of files / directories and file extensions I'm excluding
```
*~
*.so
*.dll
*.o
*.cuo
*#
*.dylib
*.real
*.cplx
*.bak
inc/
*.d
!CMakeLists.txt
bin/
lib/*.py
lib/*.pyc
.DS_Store
*.swp
build/
build_debug/
*.pyc
toolboxes/core/core_defines.h
prod/
external/
test/integration/test_cases.txt
*.h5
tags
test/integration/*.xprot
test/integration/*.xml
.atom-build.json
```



## Workflow
Initial setup 

    1. Open folder of the specific so file 

    2. Make sure you setup the launch.json file 

 

 

 

**Repeat **
    1. Build and update so file.
       a. `make -j4` 
       b. `sudo make install`
    2. Restart gadgetron 
    3. Attach to process->select gadgetron process 
    4. Create break points in the desire source file. 
    5. Trigger the corresponding library(.so) file by exectuting it with gadgetron.

 
#Todo
1. automate gadgetron process finding#
2. can we speed up build (yes -j8) and completely automate the debug process
3. git clone of your version
4. installing cmake, git, visual studio code 
 

## Use this template 

https://blogs.mathworks.com/developer/2018/06/19/mex-debugging-vscode/ 
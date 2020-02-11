### Setting up debugger with vscode remote

- Install gdb: `sudo apt-get install gdb`
- Update `launch.json`
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            "type": "cppdbg",
            "request": "launch",
            "program": "{binary_path}",
            "args": ["-g"],
            "stopAtEntry": false,
            "cwd": "{workspace}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "logging": { "engineLogging": true },
            "linux": {
                "MIMode": "gdb",
                "miDebuggerPath": "/usr/bin/gdb"
              },
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```

`sudo cmake -DCMAKE_BUILD_TYPE=Debug ..`

`sudo make -j8`

Set run arguments: Add --security=opt, seccom=unconfined
`"runArgs": [ "-u", "vsdev", "--runtime=nvidia", "--cap-add=SYS_PTRACE", "--security-opt", "seccomp=unconfined"],`

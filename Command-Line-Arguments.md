Falcon.exe and others applications are now command-line-style parameters compatible.
These arguments override the current user application configuration (defined in default.falconconfig file in %user%\AppData\Roaming\FalconFT\Falcon).
This is common used to change the server and connection string options via command line, allowing to create different shortcuts pointing to different servers.

Example:

`--server elsuper --integratedsecurity false --user debugger --password debugger --connecttimeout 3`

Shortcut Example:

`C:\FalconApp\Falcon.Client\bin\Debug\Falcon.exe --server elsuper`

Console applications (server programs) also supports --help for showing a list of parameters.

![image](https://github.com/FalconFT/FalconDocs/assets/6582934/40e6a49c-3aaa-499c-b9ef-8f645283219f)

Real Examples:

//ELSUPER SQL
--server elsuper --integratedsecurity false --user debugger --password debugger --connecttimeout 3

//LOKI SQL
--server loki --integratedsecurity false --user debugger --password debugger --connecttimeout 3

//PERIKLES
--server 192.168.12.201 --integratedsecurity false --user debugger --password debugger --employeeid 86 --authentication 2 --validate true
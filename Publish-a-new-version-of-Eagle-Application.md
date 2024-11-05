## Publish new version in a single file

The process is almost the same as publishing new versions of falcon ([[Publish a new version of Falcon Application]]) but the way to publish the application using Publisher module is slightly different.

Locate the Eagle project in the solution explorer. Should be located in:

![image](https://github.com/user-attachments/assets/53a90793-268c-41f1-8370-dc4b2f793485)

### Setting the new version number in project

The first 2 steps (version number and publish from Visual Studio) are practically equal, but in the first one we've to change the version number in the project file instead of from the AssemblyInfo file. This is because it was created as a pure NET 8 project (not migrated from a classic NET Framework project).

![image](https://github.com/user-attachments/assets/8884638d-d6ad-4a9d-b75d-e31a4817d0b5)

### Publish a new version (release optimized code)

When publishing from Visual Studio, a single executable file will be built, this is, a self-contained single file including related assemblies, but not NET libraries itself. 

In order to publish to Azure, in Publisher application we've to:

1. Select 'Publish single file' option.
2. Select the destination container (eagle) from the list, then click 'Upload' button.
3. Pick the file to upload (the previous published single file).

![image](https://github.com/user-attachments/assets/ab4c93a3-21f5-4955-9683-18e0d81a5565)
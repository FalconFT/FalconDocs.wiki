## Publish new version in a single file

The process is almost the same as publishing new versions of falcon ([[Publish a new version of Falcon Application]]) but the way to publish the application using Publisher module is slightly different.

Locate the Eagle project in the solution explorer. Should be located in:

![image](https://github.com/user-attachments/assets/53a90793-268c-41f1-8370-dc4b2f793485)

The first 2 steps (version number and publish from Visual Studio) are practically equal, but in the first one we've to change the version number in the project file instead of from the AssemblyInfo file. This is because this was created as a pure NET 8 application.

![image](https://github.com/user-attachments/assets/8884638d-d6ad-4a9d-b75d-e31a4817d0b5)

The main difference is when publishing, a single executable file will be built, this is, a file self-contained but only related assemblies, not NET libraries itself. 


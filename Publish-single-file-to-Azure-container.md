## Publish new version of a single file

Sometimes we'll need to update a single file directly to a container (new or updated Falcon module, or side applications like Eagle).

In the first case (module), we'll upload the file to the 'modules' container.

### Modules list

`Falcon.Diagnostic.Tools.exe`

`FalconDataBridge.exe`

`FalconSync.exe`

`SyncNetCore.exe`

> [!NOTE]
this list can vary in the future, adding new modules or removing old ones

> [!TIP]
All files in this container will be downloaded by Falcon application on start.

In the second, we'll upload the file to a specific container (for example Eagle application has a container named 'eagle').

But in both cases, the process is exactly the same but changing the container.

### How to publish a single file

In order to publish a single file to Azure, in Publisher application we've to:

1. Select 'Publish single file' option.
2. Select the destination container (eagle or modules) from the list, then click 'Upload' button.
3. Pick the file to upload (the previous published single file).

![image](https://github.com/user-attachments/assets/ab4c93a3-21f5-4955-9683-18e0d81a5565)

Sometimes, additional file can be uploaded automatically (dlls or json files).
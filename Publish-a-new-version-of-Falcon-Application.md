## Publish new app version (MINOR)

> [!WARNING] 
After migrating to NET 8 and leaving the classic framework behind, the way of publishing new versions has changed.

We'll continue using the Publisher utility, but before we've to:

1. Update the new version number in project
2. Publish a new version from Visual Studio (release optimized code)

After that, we can now open the Publisher utility, select 'Publish application' as usual. This is, selecting the channel (preview, public or both) and start publishing. This will create a new container in Azure Storage with the version number automatically if not exists.

### Setting the new version number in project

In Visual Studio, in the solution explorer, go to main project 'Falcon.Client' project (under 01.UI\Client\Multitarget). 

There is a resource file named App.cs in folder's folder (typical C++ resource file). This file contains the definition of the VERSION_INFO structure and all the ICON resources added to the generated assembly.

> [!WARNING] 
In order to edit this file in Visual Studio -> right click and select 'Open With' and then 'Source Code (Text) Editor' instead of double-click the file, because it launches the default Resource Editor.

![image](https://github.com/user-attachments/assets/d8f70fb2-9eae-44c0-bd60-060b44b4da89)

The resource file looks like:

'''
aa
'''

Save the file and compile the solution (Ctrl + Shift + B).

### Publish a new version (release optimized code)

In Visual Studio, in the solution explorer, right click in 'Falcon.Client' project and select 'Publish' from the context menu.
The project is configured for optimizing code using Release configuration, so the only thing we've to do is click on Publish button.

![image](https://github.com/user-attachments/assets/ee5bce3c-8b13-4dae-b220-253e531d466a)

Once the project is published, we can close the publish window and proceed to the Publisher utility to upload the published version to the azure container as usual.

[[Publish new version using 'Publisher' internal tool]]

## Publish new app version (MAJOR)

(under development)
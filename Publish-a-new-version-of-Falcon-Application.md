## Publish new app version (MINOR)

> [!WARNING] 
After migrating to NET 8 and leaving the classic framework behind, the way of publishing new versions has changed.

We'll continue using the Publisher utility, but before we've to:

1. Set the new version number in project
2. Publish a new version (release optimized code)

After that, we can now open the Publisher utility, select 'Publish application' as usual. Select the channel (preview, public or both) and start publishing. This will create a new container with the version number automatically if not exists.

### Setting the new version number in project

In Visual Studio, in the solution explorer, go to 'Falcon.Client' project (under 01.UI\Client\Multitarget). Then, open AssemblyInfo.cs file, located under Properties folder:

![image](https://github.com/user-attachments/assets/f895aa54-60ab-41b6-bec4-04444711de44)

Set the new version number (only the revision, which is the last part of version)

`[assembly: AssemblyVersion("2024.03.01.99")]`

`[assembly: AssemblyFileVersion("2024.03.01.99")]`

Save the file and compile the solution (Ctrl + Shift + B).

### Publish a new version (release optimized code)

In Visual Studio, in the solution explorer, right click in 'Falcon.Client' project and select 'Publish' from the context menu.
The project is configured for optimizing code using Release configuration, so the only thing we've to do is click on Publish button.

![image](https://github.com/user-attachments/assets/ee5bce3c-8b13-4dae-b220-253e531d466a)

Once the project is published, we can close the publish window and proceed to the Publisher utility to upload the published version to the azure container as usual.

[[Publish new version using 'Publisher' internal tool]]

## Publish new app version (MAJOR)

(under development)
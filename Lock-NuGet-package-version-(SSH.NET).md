## Overview

Sometimes a new version of a NuGet package broke something, and could be necessary locking a version that it just works.
It happened to me today with SSH.NET (used to connect to some SFTP providers). 
After upgrading from 2020.0.2 to 2023.0.0 version, connections using SSH private key authentication (KBL) just stopped working.

> Renci.SshNet.Common.SshConnectionException: 'The connection was closed by the server: ssh disconnect host not allowed to connect (HostNotAllowedToConnect).'

However, current version works fine :S
To avoid accidental upgrades using command 'Update-Package' this version must be locked in project file.
Use brackets in the version name for locking this version.

### In NET Core project:

> \<PackageReference Include="SSH.NET" **Version="[2020.0.2]**"/>

### In old NET Framework project:

> \<package id="SSH.NET" version="2020.0.2" **allowedVersions="[2020.0.2]"** targetFramework="net472" />

Happy codding,
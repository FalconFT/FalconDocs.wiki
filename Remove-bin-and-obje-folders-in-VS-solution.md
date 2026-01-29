This PowerShell script must be executed into the solution base folder, and will remove all bin and obj folders.

`Write-Host "Deleting all bin and obj folders..."`

`Get-ChildItem -Path . -Recurse -Directory -Force |`
`Where-Object { $_.Name -in @("bin", "obj") } |`
`ForEach-Object {`
    `Write-Host "Removing $($_.FullName)"`
    `Remove-Item -Recurse -Force $_.FullName`
`}`

`Write-Host "Done."`

> Handle with care

Welcome to the hhh wiki!
Import-Module ActiveDirectory
Import-Module SqlServer

$ADGroupName = "DroneSQLlukijat"
$serverInstance = "MSSQLSRV"
$databaseName = "KiinteistoDrone"
$roleName = "db_datareader"  
Useampi rooli voi olla $roleNames = @("db_datareader", "db_datawriter")

$group = Get-ADGroup -Identity $ADGroupName
$groupSid = $group.SID.Value

$loginName = "KIINTEISTO\$($group.Name)"

try {
    Invoke-Sqlcmd -ServerInstance $serverInstance -Query "CREATE LOGIN [$loginName] FROM WINDOWS WITH DEFAULT_DATABASE=[master], DEFAULT_LANGUAGE=[us_english], SID = $($groupSid);" -TrustServerCertificate
}
catch {
    Write-Host "Error creating login for ${loginName}: $_"
}

try {
    Invoke-Sqlcmd -ServerInstance $serverInstance -Query "USE [$databaseName]; CREATE USER [$loginName] FOR LOGIN [$loginName];" -TrustServerCertificate
}
catch {
    Write-Host "Error creating user for ${loginName}: $_"
}

try {
    Invoke-Sqlcmd -ServerInstance $serverInstance -Query "USE [$databaseName]; EXEC sp_addrolemember @RoleName = '$roleName', @MemberName = '$loginName';" -TrustServerCertificate
}
catch {
    Write-Host "Error adding ${loginName} to the ${roleName} role: $_"
}
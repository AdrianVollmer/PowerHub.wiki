You can create the file `profile.ps1` in `$XDG_DATA_HOME/powerhub/` which will be automatically executed when loading PowerHub on the Windows machine. This is my `profile.ps1`:

```powershell
# Make powershell tab completion behave more like bash
try {Set-PSReadlineKeyHandler -Key Tab -Function Complete} catch {}

# Put some commands that I pretty much always want to run in one function
function Run-Init {
    Param(
        [parameter(Mandatory=$False)]
        [String]$Domain = "Bloodhound"
    )
    Get-SysInfo | PushTo-Hub -Name sysinfo.txt
    Get-HubModule "PrivescCheck.ps1"
    Invoke-PrivescCheck -Extended -Report privesccheck
    PushTo-Hub "privesccheck.txt"
    Get-HubModule "sharphound.exe"
    SharpHound.exe -c All --trackcomputercalls --searchforest --zipfilename $Domain --outputdirectory (Get-Location).Path
    PushTo-Hub (Get-ChildItem "*_$Domain.zip")
    Get-HubModule "Greenshot" | Run-Exe -OnDisk
}
```
# Hub

## On the attacker machine

The hub uses PowerShell to load modules and binaries in memory. The binaries
can be executed directly from memory with
[PowerSploit's](https://github.com/PowerShellMafia/PowerSploit)
`Invoke-ReflectivePEInjection`.

Modules have to be placed in `$XDG_DATA_HOME/powerhub/modules` and can be either PowerShell
scripts, .NET or PE executables, or shell code. You can load them on the
target via PowerShell with `Load-HubModule`. Run `Help-PowerHub` for more
information.

PowerHub on the attacker system simply looks for `*.ps1` or `*.exe` files.
They need to be in their respective directory, though, so `exe` files need
to be in `modules/exe` (or at least symlinked), and so forth. The `*.ps1`
files are imported on the target via `[Scriptblock]::Create()`.

A simple interface to install modules is provided for your convenience. A few modules are pre-configured for download, such as PowerSploit, since it is so important. However, it is a [fork](https://github.com/AdrianVollmer/PowerSploit) of PowerSploit (the dev branch!) that I somewhat maintain, since PowerSploit is not maintained anymore and important functions do not work on a current Windows 10.

Sometimes, escaping characters can be quite cumbersome, so if you want to execute more sophisticated commands, you have the option to add your snippet to the clipboard and use `c=<id>` GET parameter to execute one of the clipboard entries right after loading the PowerShell script.

## On the target machine

You use the hub on the target machine by pasting the launcher shown in the web application in a PowerShell. `Help-PowerHub` will show you the commands that are now available to you together with their short aliases. `Get-Help <cmd>` should show you how to use each of those commands.

The most important ones are `List-HubModules` (or `lshm`) and `Load-HubModule` (or `lhm`). The first one shows you all the modules that are available to load, and the second one loads them onto the target. You can either use numbers or a regular expression (case insensitive) to specify which one you want to load. For example: 

* `lhm mimikatz` loads and imports `Invoke-Mimikatz.ps1`
* `lhm 1,5,7-9` loads the modules with the number 1, 5, 7, 8 and 9

Of course, you can use these series of commands remotely. It's best to immediately transfer back the results with `PushTo-Hub`. See [Examples](https://github.com/AdrianVollmer/PowerHub/wiki/Examples) for more ideas.
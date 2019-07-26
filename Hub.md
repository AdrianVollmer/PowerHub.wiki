# Hub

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

A simple interface to install modules is provided for your convenience. A few modules are pre-configured for download, such as PowerSploit, since it is so important. However, it is a [fork](https://github.com/AdrianVollmer/PowerSploit) of PowerSploit (the dev branch!) that I somewhat maintain, since PowerSploit is not maintained anymore and important functions to not work on a current Windows 10.
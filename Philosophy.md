# Philosophy

PowerHub does not come with any exploits. I believe it's best to let other people focus on developing their exploits independently, and then provide some infrastructure to transfer them conveniently and without triggering AV to the target machine if necessary.

And contrary to some trends I've been noticing I believe PowerShell is not dead yet. There seems to be a shift back to binary exploits using the .NET framework happening - see [GhostPack](https://github.com/GhostPack). First, PowerShell is still more available on end points compared to .NET. Second, the best AV evasion in my opinion is still execution in memory, which you cannot do with binaries alone. The concerns about AMSI and PowerShell logging are valid, but they can be bypassed much more easily than regular AV solutions.

So what PowerHub does is to disable AMSI and PowerShell logging first, encrypt exploits with RC4, transfer them via HTTP (more transport methods are planned), decrypt them in-memory and keep them there. Then they can be imported as script blocks or executed via reflective PE injection - thanks to PowerSploit.

While this is still not a panacea and is caught by some endpoint protection solutions, the vast majority - in particular Windows Defender and Device Guard - are fooled this way.

I also believe in good UX and aimed at making the usage of PowerHub as simple as possible. That means having a sensible default configuration, providing a clear user interface and automating as much as possible, but not more.
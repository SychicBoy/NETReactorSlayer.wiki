### Overview
Code virtualization converts the CIL code into a set of randomized instructions which are interpreted at runtime by a unique virtual machine, and this feature is not currently supported by NETReactorSlayer.
If the protected file is virtualized, NETReactorSlayer may not be able to deobfuscate it properly because .NET Reactor prevents the deobfuscation of most protections by virtualizing the methods that NETReactorSlayer performs the deobfuscation by reading their codes, if NETReactorSlayer gets failed to read those methods it's will try to invoke some of them and perform dynamic deobfuscation, but invoking is not guaranteed and in some cases, it doesn't work.

**Example:** https://www.eziriz.com/help/definitions/code_virtualization/#example-usage
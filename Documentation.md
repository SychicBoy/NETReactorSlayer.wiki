### Features
NETReactorSlayer is able to remove/fix all protections of .NET Reactor except [Code Virtualization](https://github.com/SychicBoy/NETReactorSlayer/wiki/Code-Virtualization).

### Supported versions
NETReactorSlayer supports versions 6.0 and later of the .NET Reactor.

### Usage
- **N00b users**: Just drag and drop the obfuscated file onto `NETReactorSlayer.CLI.exe`. A GUI version is also available on the .NET Framework version of NETReactorSlayer.

- **Advanced users:**

| Command | Description | Default Value |
| ------ | ------ | ------ |
| `--dec-methods` | Decrypt methods body | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--fix-proxy` | Fix proxied calls | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--dec-strings` | Decrypt strings | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--dec-rsrc` | Decrypt assembly resources | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--dec-bools` | Decrypt booleans | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--deob-cflow` | Deobfuscate control flow | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--deob-tokens` | Deobfuscate tokens | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--dump-asm` | Dump embedded assemblies | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--dump-costura` | Dump assemblies that embedded by Costura.Fody | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--inline-methods` | Inline short methods | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--rename` | Rename n(amespaces), t(ypes), m(ethods), p(rops), e(vents), f(ields) | &nbsp; &nbsp; &nbsp;&nbsp; ntmfe |
| `--rename-short` | Rename short names | &nbsp; &nbsp; &nbsp;&nbsp; False |
| `--dont-rename` | Don't rename classes, methods, etc.. | &nbsp; &nbsp; &nbsp;&nbsp; False |
| `--rem-antis` | Remove anti tamper & anti debugger | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--rem-sn` | Remove strong name removal protection | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--rem-calls` | Remove calls to obfuscator methods | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--rem-junks` | Remove junk types, methods, fields, etc... | &nbsp; &nbsp; &nbsp;&nbsp;&nbsp; True |
| `--keep-types` | Keep obfuscator types, methods, fields, etc... | &nbsp; &nbsp; &nbsp;&nbsp; False |
| `--preserve-all` | Preserve all metadata tokens | &nbsp; &nbsp; &nbsp;&nbsp; False |
| `--keep-max-stack` | Keep old max stack value | &nbsp; &nbsp; &nbsp;&nbsp; False |
| `--no-pause` | Close CLI immediately after deobfuscation | &nbsp; &nbsp; &nbsp;&nbsp; False |
| `--verbose` | Verbose mode | &nbsp; &nbsp; &nbsp;&nbsp; False |